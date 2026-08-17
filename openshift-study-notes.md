# Red Hat OpenShift — Study Notes

> Notes based on the provided OpenShift video transcript.  
> Focus: OpenShift fundamentals, Kubernetes comparison, installation options, UI/CLI, Operators, OLM, CI/CD, Routes, TLS termination, and a practical deployment flow.

---

## 1. What is OpenShift?

**Red Hat OpenShift** is an enterprise-grade Kubernetes platform/distribution.

A useful way to think about it:

```text
OpenShift = Kubernetes + Enterprise Features + Integrated Tooling + Red Hat Support
```

Kubernetes provides the core container orchestration capabilities, while OpenShift adds enterprise-oriented capabilities and integrations on top.

### Why do organizations look beyond vanilla Kubernetes?

The transcript highlights two major concerns:

1. **Support**
   - Open-source Kubernetes does not come with the same vendor support model as an enterprise product.
   - Troubleshooting difficult issues may require searching documentation, GitHub issues, or community discussions.

2. **Management overhead**
   - Kubernetes is flexible and relatively unopinionated.
   - Organizations must make many infrastructure and operational decisions themselves.
   - Managing large clusters, many nodes, or multiple clusters can become complex.

---

# 2. Quick Kubernetes Recap

A typical Kubernetes application flow is:

```text
Application
    |
    v
Container
    |
    v
Pod
    |
    v
Deployment / ReplicaSet
    |
    +----> Service ----> Service Discovery
    |
    +----> Ingress ----> Incoming Traffic
```

Other important Kubernetes resources/features mentioned:

| Resource / Feature | Purpose |
|---|---|
| Pod | Runs one or more containers |
| Deployment | Manages replicated application Pods |
| ReplicaSet | Maintains the desired number of Pods |
| Service | Provides service discovery and stable networking |
| Ingress | Controls incoming HTTP/HTTPS traffic |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive information such as passwords/tokens |
| CNI | Provides container/pod networking |
| Container Runtime | Runs containers |
| NetworkPolicy | Controls network communication |
| Admission Controls | Controls/validates API requests |
| PodDisruptionBudget | Helps maintain application availability during disruptions |
| Requests/Limits | Controls resource allocation |

---

# 3. Kubernetes Enterprise Offerings

The transcript describes enterprise Kubernetes offerings as products built around Kubernetes with additional features and support.

Examples mentioned:

- **Red Hat OpenShift**
- **Amazon EKS**
- **Microsoft AKS**
- **Google Kubernetes Engine / Google Cloud Kubernetes offering**
- **Rancher**

The important concept:

```text
Open Source Kubernetes
        |
        +---- Enterprise distribution / managed platform
                    |
                    +---- OpenShift
                    +---- EKS
                    +---- AKS
                    +---- GKE
                    +---- Rancher
```

These platforms continue to use Kubernetes concepts underneath while adding their own integrations, management capabilities, and enterprise features.

---

# 4. OpenShift Offerings

The transcript discusses two broad OpenShift models:

## 4.1 Self-Managed OpenShift

You install and manage OpenShift yourself.

The installation uses OpenShift's installer and Red Hat-oriented infrastructure components.

The transcript mentions **Red Hat Enterprise Linux CoreOS (RHCOS)** as part of the OpenShift platform.

Self-managed OpenShift can be deployed on:

- On-premises infrastructure
- Virtual machines
- Cloud infrastructure

---

## 4.2 Managed OpenShift

OpenShift is also available as managed services on cloud platforms.

The transcript mentions:

- **ROSA — Red Hat OpenShift Service on AWS**
- OpenShift service on Azure
- OpenShift service on Google Cloud
- IBM platform offerings

### Why use managed OpenShift?

The cloud/provider handles much of the underlying infrastructure management, allowing teams to focus more on applications and platform usage.

---

# 5. OpenShift Installation / Deployment Options

The transcript covers several OpenShift options.

## 5.1 High Availability (HA)

The default OpenShift installation discussed is highly available.

The transcript describes:

- 3 control-plane nodes
- Worker nodes based on workload requirements
- Significant CPU and memory requirements

The exact infrastructure requirements depend on the OpenShift version and deployment method, so always verify current official requirements before installing.

---

## 5.2 Single Node OpenShift (SNO)

**SNO = Single Node OpenShift**

Control-plane and data-plane workloads run on the same node.

The transcript describes SNO as suitable for relatively small environments and mentions a workload limit of around 70 concurrent users in the example.

Key idea:

```text
Normal HA OpenShift

Control Plane 1
Control Plane 2
Control Plane 3
       |
   Worker Nodes


Single Node OpenShift

+---------------------------+
| Control Plane + Data Plane|
|        One Node           |
+---------------------------+
```

The transcript also mentions substantial RAM/CPU requirements even for SNO.

---

## 5.3 CRC

**CRC = CodeReady Containers**

CRC is intended for running an OpenShift environment locally, similar in concept to using Minikube/Kind for Kubernetes learning.

Important:

```text
Kubernetes local learning
    -> Minikube / Kind / k3s

OpenShift local learning
    -> CRC
```

CRC still requires a relatively powerful machine.

---

## 5.4 MicroShift

**MicroShift** is a lightweight Kubernetes/OpenShift-oriented platform intended for edge use cases.

The transcript highlights:

- Edge computing
- Lightweight deployment
- Much smaller resource requirements than a full OpenShift installation

Conceptually:

```text
Cloud / Datacenter
        |
        v
Full OpenShift

Edge devices
        |
        v
MicroShift
```

---

# 6. OpenShift vs Kubernetes

A simplified comparison:

| Kubernetes | OpenShift |
|---|---|
| Open-source container orchestration platform | Enterprise Kubernetes platform |
| Highly flexible | More opinionated |
| Requires additional tooling for many capabilities | Many capabilities are integrated |
| Community support by default | Red Hat enterprise support available |
| You choose many components | OpenShift provides integrated defaults |
| CLI: `kubectl` | CLI: `oc` |
| Ingress commonly requires an Ingress Controller | Router/Ingress functionality is integrated |
| Monitoring/observability often assembled separately | Integrated observability capabilities |
| Operators can be installed separately | Operators and OLM are strongly integrated |
| CI/CD requires additional tools | Integrated CI/CD options are available |

### Key interview statement

> OpenShift is not a replacement for Kubernetes as a completely different technology. It is an enterprise platform built around Kubernetes with additional capabilities, integrations, management, security, and support.

---

# 7. Important OpenShift Features

The transcript highlights several features that OpenShift provides on top of Kubernetes.

## 7.1 Integrated CI/CD

OpenShift can provide CI/CD capabilities through integrated components/operators.

The transcript mentions:

- **Tekton** for CI/build pipelines
- **Argo CD** for CD/GitOps

Conceptually:

```text
Developer
   |
   v
Git Repository
   |
   v
Tekton / CI
   |
   v
Container Image
   |
   v
OpenShift Registry
   |
   v
Argo CD
   |
   v
OpenShift Cluster
```

---

## 7.2 Built-in Container Registry

OpenShift provides an integrated container registry capability.

Instead of depending entirely on an external registry, organizations can use the OpenShift registry as part of the platform.

---

## 7.3 Integrated Networking

The transcript mentions OpenShift networking and **SDN** as a networking capability.

OpenShift also provides an integrated routing/Ingress experience.

---

## 7.4 Observability

OpenShift provides built-in observability capabilities.

The transcript demonstrates:

- Metrics
- Alerting
- Dashboards
- Monitoring
- Tracing/observability capabilities

Example:

```text
OpenShift
   |
   +---- Metrics
   +---- Alerts
   +---- Dashboards
   +---- Monitoring
   +---- Tracing / Observability
```

This reduces the amount of separate monitoring setup required.

---

## 7.5 User Management and SSO

OpenShift supports enterprise identity integration.

The transcript mentions integrating with:

- SSO
- Active Directory
- LDAP
- External Identity Providers
- Examples such as Okta

Conceptually:

```text
User
 |
 v
Identity Provider / SSO
 |
 v
OpenShift
 |
 +---- RBAC
 +---- Developer permissions
 +---- Administrator permissions
```

This is especially important in enterprise environments.

---

## 7.6 Rich Web Console

OpenShift provides a rich web UI.

The console can be used to manage:

- Pods
- Deployments
- DeploymentConfigs
- StatefulSets
- Secrets
- ConfigMaps
- Routes
- Networking
- Metrics
- Dashboards
- Operators
- User management
- Resource quotas
- Limit ranges
- Custom Resource Definitions

---

# 8. OpenShift Namespaces

OpenShift creates and uses several namespaces out of the box.

These namespaces are associated with platform components.

One example discussed in the transcript is the OpenShift Ingress Operator namespace.

```text
OpenShift Cluster
      |
      +---- Application namespaces
      |
      +---- Platform namespaces
              |
              +---- Ingress Operator
              +---- Monitoring
              +---- Operators
              +---- Other OpenShift components
```

---

# 9. OpenShift Ingress Controller

OpenShift provides an Ingress/routing mechanism out of the box.

The transcript identifies **HAProxy** as the default router/Ingress controller discussed.

```text
Client
  |
  v
HAProxy Router
  |
  v
Service
  |
  v
Pod
```

The important advantage is that you do not need to manually install an external Ingress Controller just to get the default OpenShift routing functionality.

Other controllers can also be used/configured depending on requirements.

---

# 10. DeploymentConfig

The transcript mentions **DeploymentConfig** as an OpenShift-specific resource.

It is similar conceptually to a Kubernetes Deployment, while providing additional OpenShift-specific behavior.

For modern OpenShift/Kubernetes work, understand both:

- Kubernetes `Deployment`
- OpenShift `DeploymentConfig`

---

# 11. Operators

One of the most important OpenShift topics is the **Operator pattern**.

## 11.1 What is an Operator?

An Operator is essentially a Kubernetes controller/application that manages another application or system component.

Instead of only installing a component, an Operator can continuously manage its lifecycle and desired state.

Conceptually:

```text
Desired State
     |
     v
Operator
     |
     v
Managed Kubernetes Resources
     |
     v
Actual State
```

The Operator continuously watches the resources it manages.

---

# 12. Ways to Install Kubernetes Controllers

The transcript explains three common approaches.

## Method 1 — YAML Manifests

```bash
kubectl apply -f application.yaml
```

You directly create Kubernetes resources from YAML.

---

## Method 2 — Helm

```bash
helm install <release> <chart>
```

Helm packages Kubernetes resources into charts.

---

## Method 3 — Operators

An Operator installs and manages the application/controller and can continuously reconcile its state.

### Comparison

| Method | Main Idea |
|---|---|
| YAML | Direct resource definitions |
| Helm | Package/template Kubernetes resources |
| Operator | Install + continuously manage application lifecycle |

---

# 13. Why Operators Are Powerful

The key advantage demonstrated in the transcript is **continuous reconciliation / auto-healing**.

Suppose an Operator manages Argo CD.

```text
Operator
   |
   +---- Watches Argo CD resources
   |
   +---- Detects unexpected changes
   |
   +---- Reconciles them
   |
   +---- Restores desired configuration
```

If someone manually changes a managed ConfigMap, the Operator can detect the drift and restore the expected configuration.

This is similar in concept to GitOps reconciliation.

---

# 14. Operator Example: Argo CD

The transcript uses OpenShift GitOps / Argo CD as an example.

A simplified flow:

```text
OpenShift
   |
   v
GitOps Operator
   |
   v
Argo CD
   |
   +---- ConfigMaps
   +---- Secrets
   +---- Deployments
   +---- Other resources
```

If a managed configuration is manually changed:

```text
Expected: admin.enabled = true

Manual change:
admin.enabled = false

        |
        v

Operator detects drift

        |
        v

Operator reconciles resource

        |
        v

admin.enabled = true
```

This helps protect important platform configurations.

---

# 15. Operator vs Manual Configuration

When an Operator manages a component, you generally should not manually edit the generated/managed resources.

Instead:

```text
Wrong approach:

Edit generated ConfigMap
        |
        X
        |
Operator changes it back


Correct approach:

Modify Operator's Custom Resource
        |
        v
Operator reconciles
        |
        v
Managed resources updated
```

The Operator's **Custom Resource (CR)** is normally the desired configuration interface.

---

# 16. Custom Resources and CRDs

Operators commonly use:

- **CRD — CustomResourceDefinition**
- **CR — Custom Resource**

### CRD

Defines a new Kubernetes API resource type.

### CR

An actual object created from that custom resource type.

Example concept:

```text
CRD
 |
 +---- defines "GitOps" resource
          |
          v
       Custom Resource
          |
          v
       Operator
          |
          v
       Argo CD
```

This is one of the most important concepts to understand before working heavily with Operators.

---

# 17. Operator Lifecycle Manager (OLM)

**OLM = Operator Lifecycle Manager**

The transcript describes OLM as a mechanism for managing Operators.

It helps with:

- Installing Operators
- Updating Operators
- Managing Operator versions
- Deleting Operators
- Controlling update approval

---

## Automatic vs Manual Updates

Operators can have update approval configured.

### Automatic

```text
New Operator Version
        |
        v
OLM
        |
        v
Automatically updated
```

### Manual

```text
New Operator Version
        |
        v
Administrator reviews
        |
        v
Administrator approves update
```

Manual approval can be useful when organizations want controlled production upgrades.

---

# 18. OperatorHub

**OperatorHub** provides a catalog of Operators.

You can search for Operators for different technologies.

Examples mentioned in the transcript include:

- Argo CD / OpenShift GitOps
- Prometheus
- AWS-related Operators
- Other Kubernetes controllers

Conceptually:

```text
OperatorHub
     |
     +---- Search Operator
     |
     +---- Select Version
     |
     +---- Install
     |
     v
    OLM
     |
     v
  Operator
```

---

# 19. Why OpenShift Uses Operators Heavily

A major idea from the transcript:

> OpenShift infrastructure components are heavily managed through Operators.

This provides:

- Declarative management
- Reconciliation
- Automated lifecycle management
- Controlled upgrades
- More immutable platform configuration

This contributes to the platform's enterprise-oriented design.

---

# 20. OpenShift CLI — `oc`

OpenShift provides the **`oc` command-line client**.

It is similar to `kubectl`, but provides OpenShift-specific functionality as well.

### Kubernetes

```bash
kubectl get pods
```

### OpenShift

```bash
oc get pods
```

Because `oc` includes Kubernetes-style commands, Kubernetes knowledge transfers well to OpenShift.

---

# 21. Useful `oc` Commands

## Login

```bash
oc login <OPENSHIFT_SERVER>
```

A login command/token can also be obtained from the OpenShift console.

---

## Get Pods

```bash
oc get pods
```

## Get Pods Across Namespaces

```bash
oc get pods -A
```

## Get Services

```bash
oc get svc
```

## Get Routes

```bash
oc get route
```

## Check Current User

```bash
oc whoami
```

## Get Help

```bash
oc -h
```

## Get Pod IPs / Node Information

```bash
oc get pods -o wide
```

---

# 22. `kubectl` vs `oc`

| Kubernetes | OpenShift |
|---|---|
| `kubectl` | `oc` |
| Generic Kubernetes CLI | OpenShift CLI |
| Kubernetes resources | Kubernetes + OpenShift resources |
| Standard Kubernetes commands | Kubernetes commands + OpenShift-specific commands |

### Practical rule

If you are working on an OpenShift cluster, prefer learning and using `oc`, because it exposes OpenShift-specific capabilities.

---

# 23. OpenShift Routes

One of the most important differences to remember is:

```text
Kubernetes Ingress
        ≈
OpenShift Route
```

A **Route** exposes a service externally through OpenShift's routing layer.

Conceptual flow:

```text
Client
  |
  v
OpenShift Route
  |
  v
HAProxy Router
  |
  v
Service
  |
  v
Pod
```

---

# 24. Route vs Ingress

| Ingress | Route |
|---|---|
| Kubernetes resource | OpenShift resource |
| Controls external HTTP/HTTPS access | Provides OpenShift routing |
| TLS configuration may involve annotations/controller-specific settings | Provides OpenShift-specific TLS termination options |
| Requires an Ingress Controller | OpenShift provides router functionality |

The transcript emphasizes that OpenShift Routes make TLS termination configuration relatively straightforward.

---

# 25. Route TLS Termination

OpenShift Routes support three important TLS termination modes:

1. **Edge**
2. **Re-encrypt**
3. **Passthrough**

---

## 25.1 Edge Termination

TLS is terminated at the router.

```text
Client
  |
  | HTTPS
  v
HAProxy Router
  |
  | HTTP
  v
Service / Pod
```

Traffic from the client to the router is encrypted.

Traffic from the router to the backend is not TLS-encrypted in this model.

### Remember

```text
Client ---- HTTPS ----> Router ---- HTTP ----> Pod
```

---

# 26. Re-encrypt Termination

TLS is terminated at the router and a new TLS connection is established from the router to the backend.

```text
Client
  |
  | HTTPS
  v
HAProxy Router
  |
  | HTTPS
  v
Pod
```

### Remember

```text
Client ---- HTTPS ----> Router ---- HTTPS ----> Pod
```

This provides encryption on both segments.

---

# 27. Passthrough Termination

The router does not terminate TLS.

The TLS connection is passed through to the backend.

```text
Client
  |
  | HTTPS
  v
Router
  |
  | HTTPS
  v
Pod
```

The backend Pod handles TLS/certificates.

### Remember

```text
Edge:
    HTTPS -> Router -> HTTP

Re-encrypt:
    HTTPS -> Router -> HTTPS

Passthrough:
    HTTPS -> Router -> HTTPS
                 |
                 +-- TLS handled by backend
```

---

# 28. Route Insecure Policy

The transcript demonstrates:

```text
insecureEdgeTerminationPolicy: Redirect
```

Conceptually:

```text
HTTP request
    |
    v
OpenShift Router
    |
    v
Redirect to HTTPS
```

This means users accessing the application through HTTP are redirected to HTTPS.

---

# 29. OpenShift Application Deployment Flow

The demonstration in the transcript follows a standard Kubernetes-style deployment.

```text
Deployment
    |
    v
Pods
    |
    v
Service
    |
    v
Route
    |
    v
HAProxy Router
    |
    v
External Client
```

This is a very important flow to remember.

---

# 30. Example Deployment

The transcript demonstrates a sample application with two replicas.

Conceptually:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gin-app
spec:
  replicas: 2
```

The important idea is not the exact application, but the architecture:

```text
Deployment
   |
   +---- Pod 1
   |
   +---- Pod 2
```

---

# 31. Example Service

The demonstration creates a `ClusterIP` service.

A simplified example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: gin-app
spec:
  type: ClusterIP
  selector:
    app: gin-app
  ports:
    - port: 8080
      targetPort: 8080
```

### Important fields

- `type`
- `selector`
- `port`
- `targetPort`

The **selector must match the Pod labels**.

---

# 32. Service Selector

This is a common Kubernetes/OpenShift troubleshooting point.

Example:

```yaml
selector:
  app: gin-app
```

Pods must have:

```yaml
labels:
  app: gin-app
```

Otherwise:

```text
Service
   |
   X
No matching Pods
```

With correct labels:

```text
Service
   |
   +---- Pod 1
   |
   +---- Pod 2
```

---

# 33. Create Service with `oc`

The transcript demonstrates applying a Service manifest:

```bash
oc apply -f gin-app-svc.yaml
```

Then:

```bash
oc get svc
```

A ClusterIP service does not receive an external IP directly.

Instead, external access is provided through a Route.

---

# 34. Create a Route

The transcript demonstrates the OpenShift CLI command:

```bash
oc create route edge --service=gin-app
```

The exact command can be extended with route options such as redirect behavior.

Conceptual flow:

```text
Deployment
    |
    v
Pods
    |
    v
ClusterIP Service
    |
    v
Route
    |
    v
HAProxy
    |
    v
Internet / Client
```

---

# 35. How the Route Reaches the Pod

The OpenShift router receives the request and uses its routing configuration to forward traffic to the appropriate backend.

Conceptually:

```text
Client
  |
  v
Route
  |
  v
HAProxy
  |
  v
Service
  |
  +---- Pod 1
  |
  +---- Pod 2
```

With multiple Pods, traffic can be distributed among the available backend Pods.

---

# 36. Inspecting the Route

Use:

```bash
oc get route
```

This shows the route and assigned host.

The host can then be used to access the application.

---

# 37. Testing the Application with `curl`

The transcript demonstrates using `curl` to test the route.

For HTTP-to-HTTPS redirects, `curl` can follow redirects with:

```bash
curl -L <URL>
```

For environments with certificate verification issues, the transcript demonstrates using an insecure TLS option for testing.

> **Note:** Disabling TLS certificate verification should be treated as a testing-only workaround, not a production security practice.

---

# 38. HAProxy Router Configuration

OpenShift's HAProxy router maintains routing configuration.

The transcript demonstrates inspecting router configuration and finding the backend associated with the application.

This helps visualize:

```text
Route
  |
  v
HAProxy Configuration
  |
  v
Backend / Pod IP
```

You can inspect Pod IPs with:

```bash
oc get pods -o wide
```

---

# 39. Complete OpenShift Request Flow

This is one of the most important diagrams from the topic.

```text
                    OpenShift Cluster
                           |
                           v
                    +-------------+
Client -----------> |   Route     |
                    +-------------+
                           |
                           v
                    +-------------+
                    |   HAProxy   |
                    |    Router   |
                    +-------------+
                           |
                           v
                    +-------------+
                    |   Service   |
                    |  ClusterIP  |
                    +-------------+
                       /       \
                      /         \
                     v           v
                +--------+   +--------+
                | Pod 1  |   | Pod 2  |
                +--------+   +--------+
```

---

# 40. Important OpenShift Components

| Component | Purpose |
|---|---|
| OpenShift Console | Web-based management interface |
| `oc` | OpenShift CLI |
| HAProxy Router | Default routing component discussed |
| Route | Exposes services externally |
| Operators | Manage applications/platform components |
| OperatorHub | Catalog of Operators |
| OLM | Manages Operator lifecycle |
| RHCOS | OpenShift-oriented host OS component |
| SNO | Single Node OpenShift |
| CRC | Local OpenShift environment |
| MicroShift | Lightweight edge-oriented platform |
| Tekton | CI/build pipeline capability |
| Argo CD | CD/GitOps capability |
| OpenShift Registry | Integrated container registry |
| Observability | Metrics, alerting, dashboards, monitoring |
| Identity Providers | SSO/authentication integration |

---

# 41. Important Terms to Remember

### Kubernetes

Container orchestration platform.

### OpenShift

Enterprise Kubernetes platform/distribution with additional integrated capabilities and Red Hat support.

### Route

OpenShift resource for exposing services externally.

### HAProxy

Router/Ingress implementation discussed as OpenShift's default.

### Operator

Kubernetes controller that manages an application's lifecycle and desired state.

### OLM

Operator Lifecycle Manager; manages installation, updates, and lifecycle of Operators.

### OperatorHub

Catalog for discovering and installing Operators.

### CRD

CustomResourceDefinition; defines a custom Kubernetes API resource.

### CR

Custom Resource; an instance of a CRD.

### SNO

Single Node OpenShift.

### CRC

CodeReady Containers, used for local OpenShift environments.

### MicroShift

Lightweight OpenShift/Kubernetes-oriented platform for edge use cases.

---

# 42. Most Important Interview Questions

## Q1. What is OpenShift?

OpenShift is an enterprise Kubernetes platform that provides Kubernetes orchestration together with additional enterprise features, integrated tooling, management capabilities, and Red Hat support.

---

## Q2. What is the difference between Kubernetes and OpenShift?

Kubernetes is the open-source container orchestration platform. OpenShift is an enterprise platform built around Kubernetes that provides additional integrated capabilities such as Operators/OLM, routing, observability, identity integration, web console features, registry capabilities, and CI/CD integrations.

---

## Q3. What is an Operator?

An Operator is a Kubernetes controller that manages the lifecycle and desired state of an application or platform component.

---

## Q4. Why are Operators useful?

Operators continuously reconcile the desired state. If a managed resource changes unexpectedly, the Operator can restore the desired configuration.

---

## Q5. What is OLM?

OLM stands for Operator Lifecycle Manager. It helps install, manage, update, and control the lifecycle of Operators.

---

## Q6. What is OperatorHub?

OperatorHub is a catalog from which Operators can be discovered and installed.

---

## Q7. What is an OpenShift Route?

A Route is an OpenShift resource used to expose a Service externally through the OpenShift router.

---

## Q8. Route vs Ingress?

Ingress is a Kubernetes resource for external HTTP/HTTPS routing. Route is an OpenShift-specific resource that provides OpenShift routing functionality and convenient TLS termination options.

---

## Q9. What are the three OpenShift TLS termination types?

```text
1. Edge
2. Re-encrypt
3. Passthrough
```

---

## Q10. What is Edge termination?

TLS terminates at the router:

```text
Client --HTTPS--> Router --HTTP--> Pod
```

---

## Q11. What is Re-encrypt termination?

TLS is used on both sides:

```text
Client --HTTPS--> Router --HTTPS--> Pod
```

---

## Q12. What is Passthrough termination?

The router passes the TLS connection through and the backend handles TLS:

```text
Client --HTTPS--> Router --HTTPS--> Pod
```

---

## Q13. What is SNO?

Single Node OpenShift, where control-plane and data-plane workloads run on one node.

---

## Q14. What is CRC?

CRC (CodeReady Containers) provides a way to run an OpenShift environment locally for development/learning scenarios.

---

## Q15. What is MicroShift?

A lightweight platform aimed particularly at edge computing scenarios.

---

## Q16. What CLI is used for OpenShift?

```bash
oc
```

---

## Q17. Can `kubectl` knowledge be used with OpenShift?

Yes. OpenShift is based on Kubernetes concepts, and `oc` supports many Kubernetes-style commands. OpenShift also adds OpenShift-specific functionality.

---

# 43. Commands Cheat Sheet

```bash
# Login
oc login <OPENSHIFT_SERVER>

# Current user
oc whoami

# Get Pods
oc get pods

# Get Pods from all namespaces
oc get pods -A

# Get services
oc get svc

# Get routes
oc get route

# Get Pods with IP/node information
oc get pods -o wide

# Apply YAML
oc apply -f <file>.yaml

# Get help
oc -h

# Create an Edge Route
oc create route edge --service=<service-name>

# Follow HTTP redirects with curl
curl -L <URL>
```

---

# 44. Kubernetes-to-OpenShift Mental Mapping

```text
Kubernetes                    OpenShift
------------------------------------------------
kubectl                       oc
Ingress                       Route
Ingress Controller            HAProxy Router
Helm                          Helm
Deployment                    Deployment
ConfigMap                     ConfigMap
Secret                        Secret
Service                       Service
CRD                           CRD
Controller                    Operator
Community tooling             Integrated platform tooling
```

---

# 45. Key Architecture to Memorize

## Application Exposure

```text
User
 |
 | HTTPS
 v
OpenShift Route
 |
 v
HAProxy Router
 |
 v
ClusterIP Service
 |
 +--------+--------+
 |                 |
 v                 v
Pod 1             Pod 2
```

## Operator Architecture

```text
Custom Resource
       |
       v
   Operator
       |
       v
Managed Resources
       |
       v
Application / Platform Component
```

## CI/CD Architecture

```text
Git
 |
 v
Tekton / CI
 |
 v
Container Image
 |
 v
OpenShift Registry
 |
 v
Argo CD
 |
 v
OpenShift
```

---

# 46. What to Focus on for DevOps Interviews

Prioritize these topics:

### Must Know

- Kubernetes fundamentals
- OpenShift architecture
- Kubernetes vs OpenShift
- `oc` CLI
- OpenShift Routes
- Route vs Ingress
- HAProxy router
- Edge / Re-encrypt / Passthrough TLS
- Operators
- CRD vs CR
- OperatorHub
- OLM
- OpenShift Console
- SNO
- CRC
- MicroShift

### Good to Know

- OpenShift observability
- SSO / LDAP / Active Directory integration
- OpenShift registry
- Tekton
- Argo CD / OpenShift GitOps
- DeploymentConfig
- Machine configuration / MachineSets
- OpenShift networking

---

# 47. Quick Revision

```text
OpenShift
   |
   +---- Enterprise Kubernetes
   |
   +---- Web Console
   |
   +---- oc CLI
   |
   +---- Routes
   |       |
   |       +---- Edge
   |       +---- Re-encrypt
   |       +---- Passthrough
   |
   +---- HAProxy Router
   |
   +---- Operators
   |       |
   |       +---- OperatorHub
   |       +---- OLM
   |       +---- CRD / CR
   |
   +---- Observability
   |
   +---- User Management / SSO
   |
   +---- Integrated Registry
   |
   +---- CI/CD
   |       |
   |       +---- Tekton
   |       +---- Argo CD
   |
   +---- Deployment Options
           |
           +---- Self-managed
           +---- Managed OpenShift
           +---- SNO
           +---- CRC
           +---- MicroShift
```

---

# 48. Final Takeaways

1. **OpenShift is an enterprise Kubernetes platform.**
2. Kubernetes provides the core orchestration; OpenShift adds enterprise-oriented features and integrations.
3. OpenShift can be **self-managed or consumed as a managed service**.
4. **`oc`** is the primary OpenShift CLI.
5. **Routes** are a key OpenShift mechanism for exposing applications.
6. OpenShift's default router discussed in the transcript is **HAProxy**.
7. Learn the three Route TLS modes:
   - Edge
   - Re-encrypt
   - Passthrough
8. **Operators** continuously manage application/platform state.
9. **OLM** manages Operator lifecycle.
10. **OperatorHub** provides a catalog of Operators.
11. OpenShift provides integrated **observability, user management, routing, registry, and CI/CD capabilities**.
12. For DevOps roles, the most important OpenShift topics are **Kubernetes fundamentals + `oc` + Routes + Operators + OLM + OpenShift architecture**.
