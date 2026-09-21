# GatewayProfile CRD Design

> Status: design specification and illustrative v1alpha1 schema, not a released or API-server-validated API.

This revision defines the two-bundle design with protocol-aware request constraints. It supersedes the earlier HTTP/JSON-only and single-bundle examples. The CRD defines the API; it does not implement the controller, artifact store, policy transport, TLS inspection, or gateway enforcement.

- API group/version: `gateway.egress-gateway.github.io/v1alpha1`.
- Kind: `GatewayProfile`; resource: `gatewayprofiles`; short name: `gwp`.
- Scope: namespaced.
- Files: [Complete CRD YAML](https://raw.githubusercontent.com/wiki/egress-gateway/egress-gateway-controller/gatewayprofile-crd.yaml), [ServiceAccount and Profile YAML](https://raw.githubusercontent.com/wiki/egress-gateway/egress-gateway-controller/gatewayprofile.yaml).
- The API group uses the project's GitHub organization namespace. It is an API identifier, not a bundle-server address.

Related: [Controller Scope and Contract](Controller-Scope-and-Contract).

## Naming and ownership

| Field | Meaning | Writer |
|---|---|---|
| `spec.serviceAccountRef` | Immutable reference to the same-namespace ServiceAccount | Profile author |
| `spec.workloadPolicy.hostDenylist` | Host matchers that reject matching destinations | Profile author |
| `spec.workloadPolicy.requestConstraints` | Protocol-aware constraints with matching, optional payload decoding, and mandatory requirements | Profile author |
| `spec.egressBundle` | Pinned external OPA artifact for gateway-only policy | Policy publisher / Profile author |
| `status.workloadBundle` | Generated artifact derived from the structured workload policy | Controller |
| `status.observedGeneration` | Generation processed by the controller | Controller |
| `status.conditions` | Configuration, publication, and activation observations | Controller |

`hostDenylist` explicitly names a rejection list. `requestConstraints` expresses scoped requirements, rather than an endpoint allowlist or a promise to understand every network protocol. Each constraint has `match`, optional `decode`, and `require`.

`match` only selects the scope. `In` is a value allowlist; `NotIn` is a value denylist; `Exists` requires a present, non-null selection. None of these operators grants permission to bypass another rule or the gateway policy. There is no configurable action, rule priority, or default action in this API.

`serviceAccountRef`, `workloadPolicy`, and `egressBundle` are required. `workloadPolicy: {}` explicitly adds no baseline restrictions. Each optional rule list must be nonempty when present; omit it to configure no rules of that type. No field uses `null` as a distinct policy value.

## Complete resource example

Create the ServiceAccount, then its bound Profile, then an enabled Pod using that ServiceAccount. The namespace must already exist. This example uses the existing `default` namespace. Replace artifact references before use.

```yaml
# Design example: replace all URLs and digests with real matching artifacts.
# gRPC payload checks require a verified descriptor and a compatible runtime adapter.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: workload-a
  namespace: default
---
apiVersion: gateway.egress-gateway.github.io/v1alpha1
kind: GatewayProfile
metadata:
  name: workload-a-profile
  namespace: default
spec:
  serviceAccountRef:
    name: workload-a
  workloadPolicy:
    hostDenylist:
    - type: Exact
      value: blocked.example.com
    - type: DomainSuffix
      value: restricted.example.org
    requestConstraints:
    - name: restrict-llm-model
      match:
        hosts:
        - type: Exact
          value: llm.example.com
        http:
          methods:
          - POST
          paths:
          - /v1/chat/completions
          - /v1/responses
      decode:
        format: JSON
      require:
      - source: Payload
        pointer: /model
        operator: In
        values:
        - model-small
        - model-large
    - name: restrict-grpc-model
      match:
        hosts:
        - type: Exact
          value: inference.example.com
        grpc:
          service: inference.v1.InferenceService
          methods:
          - Generate
      decode:
        format: Protobuf
        descriptorSet:
          url: https://policies.example.com/inference/v1/descriptors.pb
          digest: sha256:abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789
      require:
      - source: Payload
        pointer: /model
        operator: In
        values:
        - model-small
        - model-large
  egressBundle:
    url: https://policies.example.com/workload-a/egress-v12.tar.gz
    digest: sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

## Binding

The standard Kubernetes `metadata.name` and resolved `metadata.namespace` identify the Profile. A manifest may omit the namespace when it is supplied by the API request or CLI context. The referenced ServiceAccount is resolved in that same namespace. Profile and ServiceAccount names may differ. Multiple Pods may share that ServiceAccount and Profile, but no two Profiles may be active bindings for the same ServiceAccount.

The schema makes the reference immutable. ServiceAccount existence and concurrency-safe one-to-one binding are controller/admission responsibilities, not guarantees of the CRD. A missing or ambiguous binding cannot be treated as an accepted enrollment. The implementation must also define handling of ServiceAccount deletion and recreation; its name alone must not be mistaken for proof of an unchanged resource instance.

Pods retain the native `spec.serviceAccountName` and one Gateway enabled label. No additional rule selector or bundle reference is required on a Pod.

## Host denylist

A host matcher has required `type` and `value` fields:

- `Exact`: matches only the specified DNS name.
- `DomainSuffix`: matches the specified name and any subdomain, on a DNS-label boundary. `example.com` matches `a.example.com` but not `notexample.com`.

Configured names are lowercase ASCII DNS names (IDNA A-labels for international names), with no scheme, port, trailing dot, wildcard, or IP literal. At evaluation time, the proxy normalizes the actual forwarding hostname consistently, including DNS case and a trailing dot. The decision must concern the destination that will actually be used, not an unverified auxiliary header.

Matching any denylist entry rejects the request. List order has no effect. This is a hostname restriction, not an IP/CIDR policy or a guarantee that every address behind a domain is blocked. Non-HTTP traffic and requests made directly to IP addresses still require the applicable gateway policy and network controls.

## Request constraints: match, decode, require

A request protocol and a payload encoding are separate concepts. HTTP and gRPC select protocol semantics; JSON and Protobuf describe how payload bytes become structured policy input. JSON-field and Protobuf-field checks share the same requirement model.

```text
Protocol adapter -> Request scope -> Optional payload decoder
                 -> Normalized request attributes -> OPA decision -> Proxy enforcement
```

Each named constraint has the following parts:

| Field | Contract |
|---|---|
| `name` | Unique stable diagnostic identifier; no priority semantics |
| `match.hosts` | Required nonempty list of destination host matchers |
| `match.http` or `match.grpc` | Exactly one protocol selector |
| `decode` | Required when any requirement selects `Payload`; otherwise optional |
| `require` | Nonempty list of requirements that must all pass |

### Protocol matching

- Match dimensions are combined with AND; alternatives within each list use OR.
- `match.http.methods` contains exact, case-sensitive uppercase HTTP method tokens.
- `match.http.paths` contains exact normalized paths without query strings or fragments. There are no regex, wildcard, or prefix matches in this version.
- Omitted HTTP methods or paths match all values of that dimension. `http: {}` therefore covers all inspectable HTTP requests at the selected hosts. An empty supplied list is invalid.
- `match.grpc.service` is the exact, case-sensitive fully qualified service name. `match.grpc.methods` contains RPC method names, not HTTP verbs. Omission matches every method of that service; an empty list is invalid.
- An HTTP selector can also match the HTTP carrier of a gRPC call. A gRPC selector additionally requires an adapter that recognizes gRPC invocation semantics. A rule must not be bypassed merely by changing a caller-provided content-type header.
- Multiple matching constraints all apply. A request outside a positively determined scope is unaffected by that constraint; nonmatching is not a global allow decision.

The proxy and upstream must agree on the interpreted target, path, and RPC method. A representation that reaches a protected upstream operation must not be classified as an unprotected route because the inspection path interprets it differently. Authors must cover every intended endpoint; a rule for one model API does not protect other APIs automatically.

### Payload decoding

This schema defines two supported combinations; their runtime integrations still need implementation and verification:

| Protocol scope | Decoder | Additional input |
|---|---|---|
| HTTP | `JSON` | None |
| gRPC | `Protobuf` | Pinned `descriptorSet.url` and `descriptorSet.digest` |

Metadata-only constraints do not require a payload decoder. JSON-encoded gRPC, plain HTTP carrying Protobuf, and other encodings are not implemented by this first schema; adding them requires an explicit adapter contract rather than guessing from bytes.

`decode.format: JSON` requires a complete JSON value with unambiguous parsing. Duplicate object keys, malformed input, unsupported content decoding, and truncation fail inspection. Payload selectors use nonempty RFC 6901 pointers; the empty root-document selector is not supported. Ordinary nested objects and array indexes can be addressed by pointer.

`decode.format: Protobuf` requires an HTTPS reference and SHA-256 digest for a binary `FileDescriptorSet` including imports. The adapter resolves the request message type from the selected service and the actual RPC method. It must validate descriptor compatibility and gRPC framing rather than feeding framed bytes directly to a generic Protobuf decoder. The descriptor is a separate artifact, not an OPA bundle, and is required at both enforcement roles when both inspect the payload.

For the proposed normalized payload contract, Protobuf values use the [ProtoJSON representation](https://protobuf.dev/programming-guides/json/): JSON field names (including `json_name` overrides), corresponding JSON value types, and standard presence/default-value behavior without forcing absent defaults into the object. `Exists` examines this normalized representation; it does not prove a field appeared explicitly on the wire. This mapping is a required adapter contract, not a claim about every OPA plugin version's existing output. Workload Proxy and Egress Gateway must use the same mapping and verified descriptor.

The artifact loader validates the descriptor digest before use. Its download, caching, and activation mechanism must be defined alongside bundle distribution. A policy update that changes its decoder dependency is not applied until the matching dependency is ready; changing a pinned reference does not require recreating Pods.

### Field and attribute selection

The following sources share the same operators:

| `source` | Selector | Applicable scope | Selection |
|---|---|---|---|
| `Payload` | `pointer` | HTTP or gRPC, with the corresponding decoder | One value from the normalized payload |
| `Header` | `name` | HTTP | All values for a normalized header name |
| `Query` | `name` | HTTP | All values for a decoded query parameter name |
| `GRPCMetadata` | `name` | gRPC | All values for a text metadata key |

`pointer` and `name` are mutually exclusive and required for their corresponding sources. Header and metadata configuration uses lowercase names; query parameter names are case-sensitive. Binary gRPC metadata (`-bin`) is outside this text selector contract. The integration validates source-specific key syntax and supported metadata types; a generic string schema alone does not establish this support.

The adapter must preserve repeated values without silently choosing the first or last. `In` and `NotIn` evaluate every selected header/query/metadata value. If the adapter cannot preserve the upstream meaning, it cannot claim that constraint is enforced. Query decoding and header normalization must agree with forwarding behavior. They must not double-decode values or invent a comma-splitting rule that changes the upstream interpretation.

| Operator | Required fields | Pass condition |
|---|---|---|
| `In` | Nonempty string `values` | Selection is present; every selected value is a string in the set |
| `NotIn` | Nonempty string `values` | Selection is present; every selected value is a string outside the set |
| `Exists` | No `values` | Selection exists and is non-null; no membership or content validation |

For payload membership checks, the selected value must itself be a string. An array is not implicitly expanded; use an explicit pointer for an element. Values are case-sensitive, with no implicit numeric conversion or trimming. `Exists` can select an object or array and does not require it to be nonempty. Missing selections fail every operator, including `NotIn`. A present empty string is distinct from a missing value and can be explicitly included in `values`.

All requirements and all matching constraints must pass. One constraint's success cannot override another's rejection. Decoding or evaluation errors are not an allow decision.

### gRPC and streaming boundaries

The [OPA-Envoy plugin](https://www.openpolicyagent.org/docs/envoy) supports descriptor-based gRPC payload decoding, with its documented built-in support limited to unary calls using uncompressed Protobuf payloads. The example targets that initial payload-inspection boundary; it is not evidence of a working integration in this project.

Metadata checks can govern invocation admission without reading payloads. That does not check each message in a stream. Client-streaming, server-streaming, bidirectional streaming, compressed payloads, and per-message authorization require explicitly verified support. A streaming method selected for payload inspection must not silently receive only a first-message check.

[Envoy External Processing](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_proc_filter) is a possible integration building block. Its body callbacks do not remove the need for gRPC message framing, buffering/backpressure, decoding, and enforcement before an offending message is forwarded. This document does not select ext_proc or add a message-processing service to the current implementation scope.

### Meaning of arbitrary requests

The extensible boundary is a protocol adapter, a payload decoder, and normalized attributes consumed by a bounded policy model. An OPA bundle supplies decision logic; it does not by itself add a wire-protocol parser.

This version defines HTTP/gRPC matching, JSON/Protobuf payload decoding, and `In`, `NotIn`, and `Exists`. It does not claim automatic support for arbitrary TCP/UDP protocols, XML, multipart payloads, WebSocket messages, raw binary predicates, or arbitrary user code. New supported protocols, formats, or operators can extend this model after their input and enforcement contracts are defined. No generic plugin registry, user-provided decoder code, or additional worker service is introduced here.

## Inspection prerequisites and resource limits

For hosts covered by request constraints, the data plane must establish the protocol visibility needed to determine scope. An opaque connection cannot be classified as unmatched merely because required HTTP or gRPC attributes are unavailable. A positively identified out-of-scope protocol is different from an uninspectable connection.

If a configured inspection is unsupported, the controller must not accept it as enforceable. If the required view, decoder, or dependency becomes unavailable during execution, affected traffic must not pass as if checked, and the current configuration must not be reported as successfully applied. Exact admission errors and update-failure recovery remain integration decisions.

Transparent proxying of end-to-end TLS does not expose application requests. Mesh mTLS does not decrypt the application's original TLS session. Shared data-plane configuration must provide the required inspection path; this schema does not enable TLS interception.

The execution configuration defines payload-buffer and decoding limits. Payloads requiring inspection that exceed those limits must be rejected rather than evaluated on partial content. Limits are platform settings, not per-Profile fields in this schema. Body parsing must preserve the same meaning as the forwarded request.

The schema bounds configuration size: up to 256 host-denylist entries, 128 request constraints, 32 host matchers per constraint, 16 HTTP methods, 64 HTTP paths or RPC method names, 32 requirements per constraint, and 128 comparison strings per requirement. These are admission limits, not traffic quotas.

## Bundle generation and enforcement

The controller validates the structured policy and required execution capabilities, combines a fixed policy implementation with its data, builds a workload bundle, and publishes an immutable artifact. It also projects protocol/decoder requirements to the relevant data-plane configuration channel. A Rego/data bundle alone does not configure Envoy filters or install a Protobuf descriptor. It records the artifact URL, archive digest, and represented Profile generation in `status.workloadBundle`. This status entry may continue to describe a previous successful generation during a failed or pending update.

The workload bundle contains only the baseline checks and their data. It is an independently generated artifact, not a runtime filter over the external egress bundle. It contains no credentials, credential-selection rules, or request mutation instructions. It is distributed to both runtime roles:

```text
workloadPolicy -> Controller -> workload bundle -> Workload Proxy
                                               -> Egress Gateway
egressBundle ----------------------------------> Egress Gateway only
```

This version does not introduce Profile inheritance. Policy publishers can reuse common modules when building external egress bundles; changing a common source does not change an already pinned artifact.

Both roles use the same data-plane image. The Workload Proxy rejects violations locally and otherwise continues to the gateway. The gateway selects the Profile from verified source identity and evaluates the same workload bundle again. It does not trust a caller's claim that local checks passed.

At the gateway, baseline authorization and egress authorization must both succeed. Egress policy cannot override a baseline rejection. Missing required policy, evaluation errors, or unavailable required inputs are not an allow decision. Successful authorization precedes permitted credential replacement and external forwarding. If a transformation changes a checked target or field, those constraints must still be satisfied for the forwarded request.

When loaded as separate OPA bundles, the policy/data roots must not conflict, and a defined decision entry point must compose the two results. Independent bundle loads are not automatically an atomic update. The integration must track the desired workload/egress artifact pair for a generation and must not report a mixture as the successfully applied current configuration. Decoder configuration and pinned descriptor dependencies are also part of the effective configuration. The exact delivery, activation, and feedback mechanism is separate implementation work.

## Dynamic updates and component ownership

```text
Profile spec changes
  -> Controller validates binding, policy, and required capabilities
  -> Controller builds/publishes workload bundle and projects execution requirements
  -> Configuration channels deliver artifacts and decoder configuration
  -> Workload Proxy activates baseline and its inspection dependencies
  -> Egress Gateway activates baseline, egress policy, and their dependencies
  -> Activation feedback updates Profile status
```

The Profile lifecycle is independent of Pod lifecycle. Supported policy changes reach running consumers without Pod replacement or an application Helm upgrade. Newly enrolled consumers obtain current desired configuration rather than a snapshot frozen at injection. Verified cached artifacts can be reused when content digests have not changed.

| Component | Ownership |
|---|---|
| External manager / policy publisher | ServiceAccount and Profile creation; structured policy, external egress bundle, and descriptor references |
| Controller | Binding validation, Pod extension, workload-bundle generation/publication, desired configuration projection, and status reconciliation |
| Istio / platform proxy configuration | Identity, mTLS, supported traffic routing and filter configuration; injection integration |
| Data-plane adapters and loaders | Protocol visibility, payload decoding, digest verification, normalized inputs, and artifact activation |
| OPA | Baseline and egress policy decisions from supplied inputs |
| Envoy / gateway execution components | Enforce decisions and forward traffic; perform permitted gateway-only transformations |
| OPAL or another selected transport | Deliver the required policy/data/configuration updates through an explicit integration |

Istio does not infer routes or filters from Rego. The installed forwarding configuration must support the destinations and inspection paths required by policy.

OPAL is not selected or made CRD-aware by these fields. Its source interface, update notifications, artifact compatibility, and activation feedback remain to be defined. Neither an OPAL notification nor an Istio label automatically installs a decoder or proves enforcement. Policy propagation is asynchronous; no instantaneous-update or bounded-latency guarantee is claimed.

The shared image can have different runtime roles, but both roles need the capability to execute the applicable baseline. Introducing a new adapter that is absent from an existing image can require a platform rollout; the no-Pod-replacement contract applies to configuration changes supported by the installed runtime.

## Status contract

| Condition | Meaning when True for the current generation |
|---|---|
| `Accepted` | The controller accepted the configuration and its ServiceAccount binding. This does not prove artifact publication or enforcement. |
| `BundleReady` | The generated workload bundle for this configuration is available from the artifact store and represented in `status.workloadBundle`. |
| `Applied` | The current desired policies are active across the defined set of enrolled workload proxies and gateway consumers, supported by activation feedback. |

Every condition includes its own `observedGeneration`. Old conditions are not evidence about a new generation. `False` reports a known unmet condition; `Unknown` reports insufficient observation. With no activation evidence or no established consumer set, `Applied` must not be reported as True. The schema does not implement consumer discovery or aggregation.

`status.observedGeneration` is processing progress. `metadata.generation`, archive digests, and OPA manifest revisions have distinct meanings; no user-managed `spec.revision` is added. Status must not contain credentials or request payloads, and does not embed an unbounded per-Pod history.

## Schema and runtime validation

The CRD uses a structural OpenAPI schema, a `/status` subresource, keyed/set list semantics, bounded strings and lists, and a CEL transition rule for the immutable binding. Bundle reference objects are atomic for server-side apply so URL and digest have one field-ownership unit. That merge setting is not an activation guarantee.

Publishers should use strict field validation to catch misspelled or obsolete fields. Unknown-field pruning is not a substitute for rejecting authoring mistakes. This version replaces the earlier illustrative `spec.bundle`, `denyHosts`, `checkedHttpRequests`, `httpRequestRules`, and `httpConstraints` shapes; those are not compatibility aliases.

Schema validation cannot establish cross-resource uniqueness, fetch and hash an artifact, resolve descriptors, inspect requests, or verify that a data plane applied a policy. These responsibilities must be implemented before the API is advertised as enforced.

The example resource contains illustrative hosts, model identifiers, and artifact references. Replace every URL and digest with a real matching artifact before exercising runtime behavior. Applying only the CRD and example does not install a working gateway.

## Validation performed

- Parsed both YAML files and checked API group/version, ServiceAccount references, and namespace consistency.
- Validated the CRD envelope against the published Kubernetes v1.33.9 OpenAPI definition.
- Checked the resource schema with JSON Schema validation and inspected structural type placement, required list keys, and status configuration.
- Verified 14 valid and 43 invalid configuration cases, including HTTP/gRPC scope unions, decoder dependencies, requirement source/operator combinations, pointers, comparison sets, artifact references, and conditions. These results apply to the requestConstraints revision; earlier HTTP-only validation counts are superseded.

No Kubernetes API-server submission was performed. CEL evaluation, server-side apply behavior, native keyed/set-list validation, controller behavior, and traffic enforcement remain unverified. The local checks are schema evidence, not an end-to-end implementation result.

## Remaining integration decisions

- Concurrency-safe SA binding uniqueness and SA deletion/recreation behavior.
- Admission cooperation with Istio; no ordering guarantee is assumed between independent mutating webhooks.
- Artifact store, retrieval authentication, descriptor delivery, and caching within existing component owners.
- Versioned normalized policy input and composed OPA decision entry points; parser/decoder conformance at both runtime roles.
- Configuration distribution, initial synchronization, update failure/recovery, and activation feedback for a defined consumer set.
- Concrete image/plugin versions and verified runtime capabilities, including body limits and supported content encodings.
- Treatment of existing connections and in-flight requests during policy changes. Per-message streaming enforcement needs a separate implementation design before it is advertised as supported.

The companion schema expresses the intended API. It does not resolve these integration decisions or imply that deployment and traffic tests have passed.

## Complete CustomResourceDefinition

The following YAML is identical to the downloadable CRD. It installs the API schema only, not an operational gateway.

<details>
<summary>Expand the full GatewayProfile CRD</summary>

```yaml
# GatewayProfile v1alpha1 design schema; not API-server or runtime validated.
# Runtime contracts: https://github.com/egress-gateway/egress-gateway-controller/wiki/GatewayProfile-CRD-Design
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: gatewayprofiles.gateway.egress-gateway.github.io
spec:
  group: gateway.egress-gateway.github.io
  scope: Namespaced
  names:
    plural: gatewayprofiles
    singular: gatewayprofile
    kind: GatewayProfile
    listKind: GatewayProfileList
    shortNames:
    - gwp
  versions:
  - name: v1alpha1
    served: true
    storage: true
    subresources:
      status: {}
    additionalPrinterColumns:
    - name: ServiceAccount
      type: string
      jsonPath: .spec.serviceAccountRef.name
    - name: Accepted
      type: string
      jsonPath: .status.conditions[?(@.type=="Accepted")].status
    - name: BundleReady
      type: string
      jsonPath: .status.conditions[?(@.type=="BundleReady")].status
    - name: Applied
      type: string
      jsonPath: .status.conditions[?(@.type=="Applied")].status
    - name: Age
      type: date
      jsonPath: .metadata.creationTimestamp
    schema:
      openAPIV3Schema:
        type: object
        description: Associates a ServiceAccount with baseline network restrictions and a gateway-only OPA bundle.
        required:
        - spec
        properties:
          apiVersion:
            type: string
          kind:
            type: string
          metadata:
            type: object
          spec:
            type: object
            description: Desired binding, baseline restrictions, and gateway-only policy artifact.
            required:
            - serviceAccountRef
            - workloadPolicy
            - egressBundle
            properties:
              serviceAccountRef:
                type: object
                description: Immutable binding to one ServiceAccount. Existence and one-to-one uniqueness require
                  runtime enforcement.
                required:
                - name
                properties:
                  name:
                    type: string
                    description: ServiceAccount name in the same namespace as this Profile.
                    minLength: 1
                    maxLength: 253
                    pattern: ^[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*$
                x-kubernetes-validations:
                - rule: self == oldSelf
                  message: The ServiceAccount binding is immutable.
              workloadPolicy:
                type: object
                description: Structured, side-effect-free baseline restrictions compiled into a workload bundle.
                  An empty object adds no baseline restrictions; gateway authorization still applies.
                properties:
                  hostDenylist:
                    type: array
                    description: Reject a request if its normalized forwarding target matches any entry.
                    minItems: 1
                    maxItems: 256
                    items:
                      type: object
                      description: DNS hostname matcher. Does not identify all IP addresses behind the name.
                      required:
                      - type
                      - value
                      properties:
                        type:
                          type: string
                          description: Exact matches one DNS name. DomainSuffix matches that name and its subdomains.
                          enum:
                          - Exact
                          - DomainSuffix
                        value:
                          type: string
                          description: Lowercase DNS name in ASCII/IDNA A-label form, without scheme, port, trailing
                            dot, or wildcard.
                          minLength: 1
                          maxLength: 253
                          pattern: ^[a-z0-9]([-a-z0-9]{0,61}[a-z0-9])?(\.[a-z0-9]([-a-z0-9]{0,61}[a-z0-9])?)*$
                          not:
                            pattern: ^[0-9]+([.][0-9]+){3}$
                    x-kubernetes-list-type: map
                    x-kubernetes-list-map-keys:
                    - type
                    - value
                  requestConstraints:
                    type: array
                    description: Reject if any matching constraint fails. Order does not affect the decision.
                    minItems: 1
                    maxItems: 128
                    items:
                      type: object
                      description: A scoped request constraint, not a global endpoint allowlist or arbitrary protocol
                        parser.
                      required:
                      - name
                      - match
                      - require
                      properties:
                        name:
                          type: string
                          description: Unique stable rule identifier used in diagnostics; it does not affect priority.
                          minLength: 1
                          maxLength: 63
                          pattern: ^[a-z0-9]([-a-z0-9]*[a-z0-9])?$
                        match:
                          type: object
                          description: Exactly one protocol selector. Dimensions are ANDed; alternatives within
                            each list are ORed.
                          required:
                          - hosts
                          properties:
                            hosts:
                              type: array
                              description: Match any listed host. Required protocol visibility must be established
                                before declaring a protocol-specific scope unmatched.
                              minItems: 1
                              maxItems: 32
                              items:
                                type: object
                                description: DNS hostname matcher. Does not identify all IP addresses behind the
                                  name.
                                required:
                                - type
                                - value
                                properties:
                                  type:
                                    type: string
                                    description: Exact matches one DNS name. DomainSuffix matches that name and
                                      its subdomains.
                                    enum:
                                    - Exact
                                    - DomainSuffix
                                  value:
                                    type: string
                                    description: Lowercase DNS name in ASCII/IDNA A-label form, without scheme,
                                      port, trailing dot, or wildcard.
                                    minLength: 1
                                    maxLength: 253
                                    pattern: ^[a-z0-9]([-a-z0-9]{0,61}[a-z0-9])?(\.[a-z0-9]([-a-z0-9]{0,61}[a-z0-9])?)*$
                                    not:
                                      pattern: ^[0-9]+([.][0-9]+){3}$
                              x-kubernetes-list-type: map
                              x-kubernetes-list-map-keys:
                              - type
                              - value
                            http:
                              type: object
                              description: HTTP request scope, including an HTTP-visible gRPC carrier when it matches.
                                An empty object matches all inspectable HTTP requests at the selected hosts.
                              properties:
                                methods:
                                  type: array
                                  description: Match any listed method. Omission means all methods.
                                  minItems: 1
                                  maxItems: 16
                                  items:
                                    type: string
                                    description: Exact, case-sensitive uppercase HTTP method token.
                                    minLength: 1
                                    maxLength: 32
                                    pattern: ^[!#$%&'*+.^_`|~0-9A-Z-]+$
                                  x-kubernetes-list-type: set
                                paths:
                                  type: array
                                  description: Match any listed path. Omission means all paths. No glob, regex,
                                    or prefix matches.
                                  minItems: 1
                                  maxItems: 64
                                  items:
                                    type: string
                                    description: Exact normalized path without a query or fragment.
                                    minLength: 1
                                    maxLength: 2048
                                    pattern: ^/[^?#\s]*$
                                  x-kubernetes-list-type: set
                            grpc:
                              type: object
                              description: A gRPC invocation scope. The adapter must identify the protocol and service/method
                                correctly.
                              required:
                              - service
                              properties:
                                service:
                                  type: string
                                  description: Exact case-sensitive fully qualified protobuf service name.
                                  minLength: 1
                                  maxLength: 256
                                  pattern: ^[A-Za-z_][A-Za-z0-9_]*(\.[A-Za-z_][A-Za-z0-9_]*)*$
                                methods:
                                  type: array
                                  description: Omission matches all methods of the named service. No implicit support
                                    for streaming payload inspection.
                                  minItems: 1
                                  maxItems: 64
                                  items:
                                    type: string
                                    description: Exact case-sensitive RPC method name, not an HTTP verb.
                                    minLength: 1
                                    maxLength: 128
                                    pattern: ^[A-Za-z_][A-Za-z0-9_]*$
                                  x-kubernetes-list-type: set
                          oneOf:
                          - required:
                            - http
                          - required:
                            - grpc
                        decode:
                          type: object
                          description: Decoder configuration. Required when any requirement reads Payload.
                          required:
                          - format
                          properties:
                            format:
                              type: string
                              description: Payload encoding, distinct from the request protocol. Protobuf requires
                                a gRPC scope in this schema.
                              enum:
                              - JSON
                              - Protobuf
                            descriptorSet:
                              type: object
                              description: Pinned binary FileDescriptorSet including imports. This is not an OPA
                                bundle.
                              required:
                              - url
                              - digest
                              properties:
                                url:
                                  type: string
                                  description: HTTPS artifact URL. The retrieval component validates URL structure
                                    and access.
                                  minLength: 1
                                  maxLength: 2048
                                  format: uri
                                  pattern: ^https://[^\s]+$
                                digest:
                                  type: string
                                  description: SHA-256 of the exact downloaded artifact bytes.
                                  pattern: ^sha256:[0-9a-f]{64}$
                              x-kubernetes-map-type: atomic
                          oneOf:
                          - properties:
                              format:
                                enum:
                                - JSON
                            not:
                              required:
                              - descriptorSet
                          - properties:
                              format:
                                enum:
                                - Protobuf
                            required:
                            - descriptorSet
                        require:
                          type: array
                          description: All requirements must pass. Order has no priority semantics. This list is
                            replaced as a unit.
                          minItems: 1
                          maxItems: 32
                          items:
                            type: object
                            description: Missing selections never satisfy a requirement, including NotIn.
                            required:
                            - source
                            - operator
                            properties:
                              source:
                                type: string
                                description: Select a decoded payload field, HTTP header/query parameter, or gRPC
                                  metadata value.
                                enum:
                                - Payload
                                - Header
                                - Query
                                - GRPCMetadata
                              pointer:
                                type: string
                                description: Nonempty RFC 6901 pointer into the canonical decoded payload; only
                                  valid for Payload.
                                minLength: 1
                                maxLength: 512
                                pattern: ^(/([^~/]|~[01])*)+$
                              name:
                                type: string
                                description: Attribute name; only valid for Header, Query, or GRPCMetadata. Header/metadata
                                  key conventions are validated by the integration.
                                minLength: 1
                                maxLength: 256
                              operator:
                                type: string
                                description: In/NotIn require present string values; Exists requires a present,
                                  non-null selection. All requirements are conjunctive.
                                enum:
                                - In
                                - NotIn
                                - Exists
                              values:
                                type: array
                                description: Nonempty comparison set for In/NotIn; forbidden for Exists.
                                minItems: 1
                                maxItems: 128
                                items:
                                  type: string
                                  description: Exact case-sensitive comparison value; no type coercion.
                                  maxLength: 256
                                x-kubernetes-list-type: set
                            allOf:
                            - oneOf:
                              - properties:
                                  source:
                                    enum:
                                    - Payload
                                required:
                                - pointer
                                not:
                                  required:
                                  - name
                              - properties:
                                  source:
                                    enum:
                                    - Header
                                    - Query
                                    - GRPCMetadata
                                required:
                                - name
                                not:
                                  required:
                                  - pointer
                            - oneOf:
                              - properties:
                                  operator:
                                    enum:
                                    - In
                                    - NotIn
                                required:
                                - values
                              - properties:
                                  operator:
                                    enum:
                                    - Exists
                                not:
                                  required:
                                  - values
                          x-kubernetes-list-type: atomic
                      allOf:
                      - anyOf:
                        - required:
                          - decode
                        - properties:
                            require:
                              items:
                                properties:
                                  source:
                                    enum:
                                    - Header
                                    - Query
                                    - GRPCMetadata
                      - anyOf:
                        - properties:
                            match:
                              required:
                              - grpc
                        - properties:
                            decode:
                              properties:
                                format:
                                  enum:
                                  - JSON
                      - anyOf:
                        - properties:
                            match:
                              required:
                              - http
                            require:
                              items:
                                properties:
                                  source:
                                    enum:
                                    - Payload
                                    - Header
                                    - Query
                        - properties:
                            match:
                              required:
                              - grpc
                            require:
                              items:
                                properties:
                                  source:
                                    enum:
                                    - Payload
                                    - GRPCMetadata
                      - anyOf:
                        - properties:
                            match:
                              required:
                              - http
                        - properties:
                            decode:
                              properties:
                                format:
                                  enum:
                                  - Protobuf
                    x-kubernetes-list-type: map
                    x-kubernetes-list-map-keys:
                    - name
              egressBundle:
                type: object
                description: Externally published policy bundle loaded only at the Egress Gateway. Its decision
                  cannot override a baseline rejection.
                required:
                - url
                - digest
                properties:
                  url:
                    type: string
                    description: HTTPS URL of a gzip-compressed OPA bundle. Retrieval support and access are validated
                      by the fetching component.
                    minLength: 1
                    maxLength: 2048
                    format: uri
                    pattern: ^https://[^\s]+$
                  digest:
                    type: string
                    description: SHA-256 of the exact downloaded archive bytes, not a Git SHA or manifest revision.
                    pattern: ^sha256:[0-9a-f]{64}$
                x-kubernetes-map-type: atomic
          status:
            type: object
            description: Controller-owned observations, updated through the status subresource. Publication is not
              data-plane activation.
            properties:
              observedGeneration:
                type: integer
                format: int64
                minimum: 0
                description: Latest Profile generation processed by the controller; does not imply acceptance or
                  activation.
              workloadBundle:
                type: object
                description: Latest successfully published generated workload bundle. May describe an older generation
                  while a new one is being processed.
                required:
                - url
                - digest
                - observedGeneration
                properties:
                  url:
                    type: string
                    description: HTTPS URL of a gzip-compressed OPA bundle. Retrieval support and access are validated
                      by the fetching component.
                    minLength: 1
                    maxLength: 2048
                    format: uri
                    pattern: ^https://[^\s]+$
                  digest:
                    type: string
                    description: SHA-256 of the exact downloaded archive bytes, not a Git SHA or manifest revision.
                    pattern: ^sha256:[0-9a-f]{64}$
                  observedGeneration:
                    type: integer
                    format: int64
                    minimum: 0
                    description: Profile generation whose workloadPolicy is represented by this generated artifact.
                      Read with the conditions for that generation.
                x-kubernetes-map-type: atomic
              conditions:
                type: array
                description: 'Accepted: configuration/binding accepted. BundleReady: generated artifact published.
                  Applied: current policy active at the defined consumer set, supported by feedback.'
                minItems: 0
                maxItems: 32
                items:
                  type: object
                  required:
                  - type
                  - status
                  - observedGeneration
                  - lastTransitionTime
                  - reason
                  - message
                  properties:
                    type:
                      type: string
                      description: Condition type, including Accepted, BundleReady, and Applied. Additional types
                        may be introduced.
                      minLength: 1
                      maxLength: 316
                      pattern: ^([a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*/)?[A-Za-z]([A-Za-z0-9_.-]*[A-Za-z0-9_])?$
                    status:
                      type: string
                      description: Observed condition status. Unknown is not success.
                      enum:
                      - 'True'
                      - 'False'
                      - Unknown
                    observedGeneration:
                      type: integer
                      format: int64
                      minimum: 0
                      description: Profile generation on which this condition is based.
                    lastTransitionTime:
                      type: string
                      description: Time the condition status last changed, not a timestamp for every reconciliation.
                      format: date-time
                    reason:
                      type: string
                      description: Machine-readable reason for this observation.
                      minLength: 1
                      maxLength: 1024
                      pattern: ^[A-Za-z]([A-Za-z0-9_,:]*[A-Za-z0-9_])?$
                    message:
                      type: string
                      description: Human-readable explanation. Must not contain credentials or request bodies.
                      maxLength: 32768
                x-kubernetes-list-type: map
                x-kubernetes-list-map-keys:
                - type
```

</details>

## References

- [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md)
- [Kubernetes CRD schemas, CEL validation, and subresources](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)
- [JSON Pointer: RFC 6901](https://www.rfc-editor.org/rfc/rfc6901.html)
- [OPA-Envoy request inputs](https://www.openpolicyagent.org/docs/envoy/primer)
- [Envoy authorization request buffering](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/ext_authz/v3/ext_authz.proto)
- [OPA bundle ownership and multiple sources](https://www.openpolicyagent.org/docs/management-bundles#multiple-sources-of-policy-and-data)

- [OPA-Envoy gRPC payload decoding](https://www.openpolicyagent.org/docs/envoy)
- [ProtoJSON representation](https://protobuf.dev/programming-guides/json/)
- [Envoy external processing](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_proc_filter)
