# GatewayProfile CRD Design

> Status: agreed design direction; API schema and integration details are pending. The examples are illustrative templates, not a released or Kubernetes API-server-validated API.
>
> Related: [Controller Scope and Contract](Controller-Scope-and-Contract).

## 1. Design decision

The initial GatewayProfile specification contains two inputs:

1. A binding to one Kubernetes ServiceAccount.
2. A reference to one complete, versioned OPA authorization bundle.

The Profile does not also define inline rules or Profile inheritance. Common rules and workload-specific rules/data are composed when the bundle is built.

This minimal specification has an explicit prerequisite: the platform provides a shared traffic-processing configuration for Envoy and Istio. Differences between Profiles are expressed through OPA authorization policies. A bundle reference does not describe every possible network-governance capability.

## 2. Resource shape

The following field names are proposed. The API group, served version, resource scope, and final schema remain to be selected. This example assumes a namespaced Profile referencing a ServiceAccount in the same namespace.

```yaml
apiVersion: gateway.example.com/v1alpha1
kind: GatewayProfile
metadata:
  name: workload-a
  namespace: workloads
spec:
  serviceAccountRef:
    name: workload-a
  bundle:
    url: https://policies.example.com/workload-a/v12/bundle.tar.gz
    digest: sha256:<bundle-content-digest>
```

| Field | Meaning | Writer |
|---|---|---|
| `metadata.name` / `metadata.namespace` | Kubernetes resource identity | External management system |
| `metadata.uid` | Identity of this resource instance | Kubernetes |
| `metadata.generation` | Desired-state generation maintained by Kubernetes | Kubernetes |
| `spec.serviceAccountRef.name` | ServiceAccount associated with the Profile | External management system |
| `spec.bundle.url` | Location of the complete OPA bundle | Policy publisher or external management system |
| `spec.bundle.digest` | SHA-256 digest of the downloaded bundle archive bytes | Policy publisher or external management system |
| `status` | Observed processing and activation information | Controller, based on available evidence |

An immutable artifact URL is recommended. The digest identifies the artifact content; it is not a Git commit SHA or a human-readable release number.

## 3. ServiceAccount and Pod contract

- One Profile binds to one ServiceAccount; a ServiceAccount can be bound to at most one Profile.
- Multiple Pods may share that ServiceAccount and Profile.
- A Pod supplies its native `spec.serviceAccountName` and one custom Gateway `enabled` label. It does not supply a Profile selector or bundle reference.
- The controller resolves the binding using the Pod's namespace and ServiceAccount.
- The external workload manager owns Pod creation, replacement, and deletion.

The standard sequence remains: create the ServiceAccount, create its bound Profile, then create the enabled Pod once enrollment prerequisites are satisfied.

Cross-resource uniqueness is not provided by the reference field alone. Its enforcement mechanism remains open. Same-namespace binding and an immutable ServiceAccount reference are proposed defaults, not finalized schema requirements. Deletion, recreation, and rebinding semantics also require design.

## 4. Bundle contract and common rules

The bundle contains the complete authorization policy and static data required by the Profile. A policy publisher builds and validates it before updating the Profile reference.

```text
Common policy modules + Workload-specific policy and static data
                              |
                       Build and validate
                              |
                      Versioned OPA bundle
                              |
                     GatewayProfile reference
```

Several Profiles may reference the same bundle. Different bundles may reuse the same common modules. Rule composition, precedence, and the treatment of shared constraints belong to the policy implementation and build process, not to a new inheritance language in the controller.

A common-module change does not silently change a pinned bundle. The publisher rebuilds affected bundles and updates the corresponding Profile references. Automatic propagation through a live parent-Profile relationship is outside this initial design.

The Gateway and bundle must share a defined evaluation interface:

- The policy decision entry point.
- The input shape, including verified workload identity and available destination/request attributes.
- The decision output and how the Gateway interprets it.
- Supported OPA/Rego compatibility and bundle contents.

Those details remain open. The controller does not compile business rules into Rego. OPA may compile Rego while loading a bundle.

## 5. Envoy and Istio configuration

Envoy configuration is still necessary. It can be supplied by platform configuration and controller automation rather than repeated in each Profile.

| Configuration | Owner/source | Profile input needed? |
|---|---|---|
| Shared authorization integration, timeout and failure behavior, baseline mTLS, and egress path | Platform installation/configuration; controller manages associations; Istio distributes supported proxy configuration | Not when shared across Profiles |
| Association between workload identity, Profile, and target bundle | Controller derives it from the ServiceAccount binding | Existing binding and bundle reference |
| Per-Profile differences in egress selection, connection limits, routing, or TLS handling | Requires an explicit configuration source and execution contract | Additional input would be necessary if such differences are required |

Istio does not read Rego and infer Envoy routes or filters. For example, Istio external authorization uses an explicitly configured extension provider and a `CUSTOM` AuthorizationPolicy at the selected enforcement point. Choosing that point and ensuring traffic reaches it remain integration work; sidecar injection alone does not complete it.

The forwarding infrastructure must support the destinations that policy may authorize. Allowing a domain in a bundle does not automatically create its network route.

The initial Profile therefore represents authorization differences on top of a shared execution configuration. Future requirements for additional per-Profile network behavior must define their own inputs; they are not implicitly covered by the bundle.

## 6. Updates without Pod replacement

```text
Publisher updates Profile bundle reference
                  |
Controller reconciles the desired configuration
                  |
Configuration channel delivers the target to the relevant data plane
                  |
Data plane obtains, verifies, and loads the bundle
                  |
Activation evidence is reported
```

Changing the target bundle updates authorization without recreating Pods or upgrading the application's Helm release. A newly enrolled instance must obtain the current target, rather than a policy snapshot permanently frozen at Pod creation.

A change to the target bundle requires ensuring that artifact is available and activated. An unrelated Profile change does not require downloading identical content again; a verified cached artifact may be reused.

The native OPA bundle mechanism supports dynamic loading and HTTP caching. However, a custom CRD `digest` field does not automatically enable archive-digest verification in OPA. The integration must implement the stated verification contract. Native OPA bundle signature verification is a separate mechanism.

The mechanism that delivers changed bundle references to running instances remains open. Writing a URL into the Pod only during injection is insufficient. Native OPA bundle/discovery mechanisms and OPAL must be evaluated against this requirement; OPAL is not mandated by the CRD shape. OPAL's API bundle source is not identical to the native OPA Bundle format.

## 7. Status and version semantics

| Identifier or observation | Meaning |
|---|---|
| Profile `metadata.generation` | Desired Profile configuration generation |
| Profile `status.observedGeneration` (proposed) | Generation processed by the controller |
| Bundle digest | Exact target artifact content |
| OPA bundle manifest `revision` | Publisher-assigned policy revision identifier |
| Data-plane activation report | Evidence that a particular consumer activated a particular artifact/revision |

The proposed status model uses a separate status subresource and conditions for binding validity, configuration acceptance, synchronization, and activation where evidence exists. Exact fields and condition names remain open.

A successful Kubernetes write, controller reconciliation, notification delivery, download, and activation are different events. `observedGeneration` does not prove activation. With several consumers sharing a Profile, reporting that all have applied a version requires a defined consumer set and feedback model; a single ambiguous `Ready` flag is insufficient.

## 8. Remaining design decisions

1. API group/version, resource scope, exact fields, and schema validation.
2. ServiceAccount uniqueness enforcement, reference mutability, and deletion/recreation behavior.
3. Gateway-to-OPA input, entry point, output, and compatibility contract.
4. Bundle retrieval authentication, digest verification, and any signature requirements.
5. Dynamic delivery of bundle references, initial synchronization, recovery, and OPAL's role, if any.
6. Activation feedback, multi-consumer status semantics, first-load and update-failure behavior, and propagation expectations.
7. Shared Envoy/Istio execution configuration, enforcement placement, and handling of existing connections after policy updates.

These are details to resolve before implementation, not additional features already selected.

## 9. Complete YAML examples

These examples make the proposed schema concrete without finalizing the open decisions above. They use the placeholder API group `gateway.example.com`, version `v1alpha1`, namespaced Profiles, same-namespace ServiceAccount references, immutable ServiceAccount bindings, and HTTPS-only bundle URLs. Replace the example bundle URL and digest with a real matching artifact.

### 9.1 CustomResourceDefinition

The CRD declares the resource schema, field validation, the status subresource, and additional `kubectl get` columns. It does not deploy a controller, OPA, Envoy, or Istio integration.

```yaml
# Illustrative API: group, HTTPS-only URLs, and immutable SA binding are proposals.
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: gatewayprofiles.gateway.example.com
spec:
  group: gateway.example.com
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
          jsonPath: '.status.conditions[?(@.type=="Accepted")].status'
        - name: Applied
          type: string
          jsonPath: '.status.conditions[?(@.type=="Applied")].status'
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
      schema:
        openAPIV3Schema:
          type: object
          description: Binds a ServiceAccount to a pinned OPA authorization bundle.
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
              required:
                - serviceAccountRef
                - bundle
              properties:
                serviceAccountRef:
                  type: object
                  description: Immutable reference to a ServiceAccount in this Profile's namespace.
                  required:
                    - name
                  x-kubernetes-validations:
                    - rule: self == oldSelf
                      message: The ServiceAccount binding is immutable.
                  properties:
                    name:
                      type: string
                      minLength: 1
                      maxLength: 253
                      pattern: '^[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*$'
                      description: Name of the ServiceAccount in the same namespace.
                bundle:
                  type: object
                  description: Desired complete OPA authorization bundle; this reference may be updated.
                  required:
                    - url
                    - digest
                  properties:
                    url:
                      type: string
                      minLength: 1
                      maxLength: 2048
                      pattern: '^https://[^\s]+$'
                      description: HTTPS download URL. The integration also validates URL structure and retrieval support.
                    digest:
                      type: string
                      pattern: '^sha256:[0-9a-f]{64}$'
                      description: SHA-256 of the downloaded archive bytes; verified by the bundle-loading integration.
            status:
              type: object
              description: Controller observations; never proof of activation without data-plane feedback.
              properties:
                observedGeneration:
                  type: integer
                  format: int64
                  minimum: 0
                  description: Most recent Profile generation processed by the controller, whether successful or not.
                conditions:
                  type: array
                  description: Accepted describes configuration acceptance; Applied requires defined data-plane activation evidence.
                  x-kubernetes-list-type: map
                  x-kubernetes-list-map-keys:
                    - type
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
                        minLength: 1
                        maxLength: 316
                        pattern: '^([a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*/)?[A-Za-z]([A-Za-z0-9_.-]*[A-Za-z0-9_])?$'
                      status:
                        type: string
                        enum:
                          - "True"
                          - "False"
                          - "Unknown"
                      observedGeneration:
                        type: integer
                        format: int64
                        minimum: 0
                        description: Profile generation on which this condition is based.
                      lastTransitionTime:
                        type: string
                        format: date-time
                      reason:
                        type: string
                        minLength: 1
                        maxLength: 1024
                        pattern: '^[A-Za-z]([A-Za-z0-9_,:]*[A-Za-z0-9_])?$'
                      message:
                        type: string
                        maxLength: 32768
```

### 9.2 ServiceAccount and GatewayProfile

Create the ServiceAccount before its Profile. The example uses the existing `default` namespace. `metadata.name` and `metadata.namespace` are standard Kubernetes fields identifying each resource; the Profile and ServiceAccount names do not have to match. The Profile's `spec.serviceAccountRef.name` establishes the association.

For a namespaced resource, a manifest may omit `metadata.namespace` when the namespace is supplied by the request, for example through `kubectl -n team-a`. The resolved Profile namespace is also used to resolve the ServiceAccount reference in this design.

```yaml
# Create this example in an existing namespace.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: workload-a
  namespace: default
---
apiVersion: gateway.example.com/v1alpha1
kind: GatewayProfile
metadata:
  name: workload-a
  namespace: default
spec:
  serviceAccountRef:
    name: workload-a
  bundle:
    url: https://policies.example.com/workload-a/v12/bundle.tar.gz
    # Replace the sample URL and digest with a real matching artifact.
    digest: sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

### 9.3 Status and validation boundaries

Users submit the desired configuration in `spec`. The controller writes observations through `/status`:

- `Accepted` describes acceptance of the Profile configuration and binding, not successful bundle loading.
- `Applied` may report success only with activation evidence for the defined data-plane consumer set. Its aggregation and feedback contract is still pending.
- Each condition carries its own `observedGeneration`; the top-level field reports overall controller processing progress and is not proof of enforcement.

The schema validates the digest's syntax, not the downloaded content. Its URL pattern performs only a basic HTTPS/non-whitespace check. URL structure and retrieval support are checked by the integration. ServiceAccount existence and one-to-one binding require controller/admission behavior; cross-resource uniqueness cannot be established by the local schema or CEL rule shown here. The CEL rule only makes the reference immutable on update.

The source examples were parsed as YAML and checked for selected field consistency, including the example digest format, API group/version, and presence of the status subresource. They have not been submitted to a Kubernetes API server; structural-schema acceptance, CEL validation, and runtime behavior remain unverified.

## References

- [Kubernetes custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [OPA bundles](https://www.openpolicyagent.org/docs/management-bundles)
- [OPA configuration](https://www.openpolicyagent.org/docs/configuration)
- [OPA-Envoy plugin](https://www.openpolicyagent.org/docs/envoy)
- [Istio external authorization](https://istio.io/latest/docs/tasks/security/authorization/authz-custom/)
- [OPAL API bundle source](https://docs.opal.ac/tutorials/track_an_api_bundle_server/)
- [Kubernetes CRD validation and status subresources](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)
- [Kubernetes API conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md)
