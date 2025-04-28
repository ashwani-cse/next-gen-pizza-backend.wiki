## What is a Service in Kubernetes?

In Kubernetes, a **Service** is an **abstract way to expose an application running on a set of Pods as a network service**.

### Problem it solves:
- Pods have short lifetimes. Their IP addresses can change anytime.
- Directly connecting to Pods is unreliable.

### Solution:
- Services provide a **stable IP** and **DNS name**.
- They ensure **load balancing** between healthy Pods.
- Services make it easy for communication inside and outside the Kubernetes cluster.

---

## Why Do We Need Services?

| Reason                | Explanation                                                      |
| --------------------- | ---------------------------------------------------------------- |
| Stability             | Pods change but Service IP remains constant.                    |
| Load Balancing        | Distributes incoming traffic evenly across multiple Pods.      |
| Service Discovery     | DNS automatically maps Service names to IP addresses.           |
| External Exposure     | Services can expose your application to the outside world.     |
| Security and Policies | You can define network policies around Services.                |

---

## Key Concepts Behind Services

- **Selectors:** Used to find matching Pods based on labels.
- **Endpoints:** List of IP addresses the Service routes to (auto-managed).
- **Service IP:** Virtual IP (VIP) allocated to the Service.
- **kube-proxy:** A component on each node that helps in routing traffic to correct Pods.
- **Session Affinity (optional):** Pin a client to a specific Pod.

---

## How Services Work Internally

1. A Service is created with a label selector.
2. Kubernetes automatically creates an **Endpoint** object containing Pod IPs matching the selector.
3. `kube-proxy` on each node watches these Endpoints.
4. Traffic to the Service IP is load-balanced to one of the backend Pods.

---

### Types of Kubernetes Services

| Type            | Usage                                                           |
| --------------- | --------------------------------------------------------------- |
| ClusterIP (default) | Internal communication only within the cluster.                 |
| NodePort        | Exposes Service on each Node's IP at a static port (e.g., 30000-32767). Useful for basic external access. |
| LoadBalancer    | Requests a cloud provider's external LoadBalancer. Used in AWS, GCP, Azure, etc. |
| ExternalName    | Maps Service to an external DNS name (like api.external-service.com). No Pods needed. |

---

> ✅ This section ensures you don't need to re-read the topic again! Full understanding for real-world Kubernetes projects!

---

## Real-Time Project Tips

- Always label your Pods properly. Services depend heavily on labels.
- When using LoadBalancer Services, ensure cloud firewall rules are properly configured.
- Use `readinessProbes` to prevent Service from sending traffic to unready Pods.
- Headless Services are critical for Stateful applications like databases.
- Combine Ingress + Service for proper routing and TLS termination.
- For zero downtime deployments, use Rolling Updates and ensure your Service is targeting healthy replicas.

---

## Conclusion

- **Service = stable way to reach Pods.**
- Without Services, it would be hard to build scalable, reliable applications in Kubernetes.
- Mastering Services is essential for real-world Kubernetes deployments.

---

# ClusterIP Service

- **ClusterIP** is the **default** Kubernetes Service type.
- It exposes a Service **internally** within the cluster.
- No external access from outside the cluster.
- **Stable IP** and **DNS** (e.g., `my-service.default.svc.cluster.local`).


```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-backend-service  # Service name accessible inside the cluster
  labels:
    app: my-backend  # Labels help organize and identify the service
spec:
  selector:
    app: my-backend  # Select Pods with the matching label
  ports:
    - port: 80        # The port exposed by the service for internal communication
      targetPort: 8080 # The actual port where backend Pods are running
      protocol: TCP    # Protocol to be used for communication (TCP is common)
  clusterIP: None     # (Optional) You can leave it blank for a random ClusterIP or specify None for a Headless service
  type: ClusterIP     # Ensures the service is only accessible inside the cluster
  sessionAffinity: None # Session affinity ensures that a request from a client always goes to the same Pod, but it's typically not needed for most backend services
```
### `metadata.name`
- The name of the service that will be used for internal DNS resolution.

### `spec.selector`
- This matches Pods labeled with `app: my-backend`. It defines which Pods will be behind this service.

### `ports`
- Defines the Service port (`80`) and the target port (`8080`) inside the Pod where traffic should be sent.

### `clusterIP`
- `None`: This can be used if you need a headless service (useful for stateful services like databases). By default, a random ClusterIP is allocated, but you can specify a custom IP if needed.

### `sessionAffinity`
- This can be set to `ClientIP` if you want traffic from the same client to always hit the same Pod.

---

### How Traffic Flows to ClusterIP Service

#### Traffic Routing and DNS Resolution
- Kubernetes uses `kube-proxy` to route traffic to healthy Pods behind the service.
- The service name is mapped to its ClusterIP using the internal DNS system.

#### Example DNS Name:
`my-backend-service.default.svc.cluster.local`

- `my-backend-service`: The service name.
- `default`: The namespace (can be customized).
- `svc.cluster.local`: The default DNS domain in a Kubernetes cluster.

Consider two microservices:

- **Service A** (backend API), exposed via a ClusterIP service.
- **Service B** (frontend), which accesses Service A using its DNS name.

Service B sends requests to `my-backend-service.default.svc.cluster.local`, which resolves to the ClusterIP and load-balances traffic to the Pods.

#### Accessing ClusterIP Service Internally

- **Same namespace:** `http://my-backend-service:80`
- **Different namespace:** `http://my-backend-service.default.svc.cluster.local`

#### Example:
If Service B is in the `frontend` namespace, access the service with:

```python
backend_service_url = "http://my-backend-service.default.svc.cluster.local:80/api/data"
```

# NodePort Service 
- It exposes the service on a static port on every node in the cluster, making the service accessible from outside the cluster, allowing external traffic to access it via <NodeIP>:<NodePort>.
- **Impact if a Node Goes Down:** Kubernetes will reschedule the pod on another available node (e.g., Node 1 or Node 2) to maintain the desired state or high availability.

## Accessing the Service

External clients can access the service via `<NodeIP>:<NodePort>`, where:

- **NodeIP**: The IP address of any node in the Kubernetes cluster.
- **NodePort**: A port assigned by Kubernetes or defined by the user.

The service remains accessible even if one node is down, as it can still be reached through other nodes in the cluster.

## 5. Port Range

- Kubernetes assigns a port (within the range 30000-32767 by default) on every Node to allow external access.
- The range can be customized in Kubernetes configurations (e.g., using `--service-node-port-range` in the API server configuration).

## 6. Use Cases

- **Exposing Services**: Commonly used to expose services like web apps or databases to external clients.
- **Cluster-Wide Access**: Ideal when you want to expose a service across all nodes without an external load balancer.
- **Development and Testing**: Useful in development environments where direct access via node IP is sufficient and no external load balancer is required.

## 7. Limitations

- **Port Range Restriction**: NodePort can only use ports within the `30000-32767` range, which may not suit all services.
- **No Load Balancing**: Does not balance traffic across multiple ports, which may result in uneven traffic distribution.
- **Security Risks**: Exposing services on public IPs can pose a security risk since anyone can access the service if they know the IP and port.
- **No Cross-Node Traffic Balancing**: Traffic isn't intelligently routed to multiple replicas of the service, potentially overloading nodes.

## 8. Alternative Options

- **LoadBalancer**: Use when your cloud provider supports it to automatically create an external load balancer that manages traffic.
- **Ingress Controller**: Ideal for HTTP/HTTPS traffic, providing advanced routing, SSL termination, and external access via an Ingress resource.


### Example YAML:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-backend-service  # Service name accessible from inside and outside the cluster
  labels:
    app: my-backend  # Labels help organize and identify the service
spec:
  selector:
    app: my-backend  # Select Pods with the matching label
  ports:
    - port: 80        # The port exposed by the service internally
      targetPort: 8080 # The actual port inside the Pod where backend is running
      nodePort: 30080  # The external port on each Node, accessible from outside
      protocol: TCP    # Protocol to be used for communication (TCP is common)
  type: NodePort       # Ensures the service is exposed to the external world
  sessionAffinity: None # Session affinity ensures that a request from a client always goes to the same Pod, but it's typically not needed for most backend services
```
# LoadBalancer Service

A **LoadBalancer** service type exposes the service externally using the cloud provider's load balancer. It provisions an external IP address that routes traffic to the Kubernetes service.

## 1. Key Points

- LoadBalancer is a Kubernetes Service type that provisions an external Load Balancer (e.g., from AWS ELB, GCP Load Balancer, Azure LB) and exposes your Service to the internet.
- It allows external clients to access the Service using a public IP (or DNS name).
- Built-in integration with cloud provider's load balancing resources.

## 2. YAML Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-backend-service
  labels:
    app: my-backend
spec:
  selector:
    app: my-backend
  ports:
    - port: 80        # Exposed port for external traffic
      targetPort: 8080 # Pod's internal port where the app is running
      protocol: TCP
  type: LoadBalancer   # Exposes the service externally using a cloud load balancer
  sessionAffinity: None
```
## 3. Accessing the Service
- After the service is created, Kubernetes provides an external IP.
- You can access your service at http://<External-IP>:<Port>.

## 🛑 Kubernete provided LoadBalancer is not fine-grained:

- By default, Kubernetes LoadBalancer **only** creates a **basic setup**.
- **Issues:**
  - Health checks may hit wrong paths or ports (e.g., `/` instead of `/health`).
  - No smart control over timeouts and connection draining.
  - No protection from bad traffic or attacks.
- **Result:**  
  → Your app may behave **unstably** under real-world traffic.

## ✅ Why GKE (Google Cloud) Provides BackendConfig:

- **BackendConfig** gives **fine control** over how the LoadBalancer works.
- It **fixes the gaps** in default Kubernetes LoadBalancer behavior.

## 🛠️ What is BackendConfig?

- A **special setting** in GKE that **customizes** the LoadBalancer for your app.
- You can:
  - **Health checks:** Customize paths, ports, and response timeouts.
  - **Timeouts and connection draining:** Control how long to wait for responses, and ensure smooth shutdowns.
  - **Cloud Armor integration:** Protect your service from malicious traffic with security policies.

## 📝 Step-by-Step Guide to Configure LoadBalancer with BackendConfig
Now, let’s walk through how you can create a production-grade LoadBalancer with a customized BackendConfig for your GKE cluster.

### ⚙️ Step 1: Create the BackendConfig Resource

First, you need to define a **BackendConfig** resource.  
This includes custom settings for **health checks**, **timeouts**, **connection draining**, and **security**.

#### 📄 Example BackendConfig YAML:

```yaml
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: my-backendconfig
  namespace: default  # The namespace where your service is running
spec:
  healthCheck:
    path: "/healthz"             # Custom health check path
    port: 8080                   # Port where your app is running
    initialDelaySeconds: 5       # Initial delay before the first health check
    periodSeconds: 10            # Interval between health checks
    timeoutSeconds: 5            # Timeout for health checks
    successThreshold: 1          # Successful checks needed to mark as healthy
    failureThreshold: 3          # Failed checks to mark as unhealthy
  connectionDraining:
    drainingTimeoutSec: 30       # Time to gracefully drain connections
  timeoutSec: 60                 # Maximum response timeout for requests
  securityPolicy:
    name: my-cloud-armor-security-policy  # Cloud Armor policy for security
  customRequestHeaders:
    - name: "X-Custom-Header"
      value: "value"             # Example custom header
```
### 🔗 Step 2: Link BackendConfig to the LoadBalancer Service

Now that you’ve defined the **BackendConfig**,  
you need to **link it** to your **LoadBalancer Service** using an **annotation**.  
This ensures that your **GKE LoadBalancer** uses the custom settings from BackendConfig.

#### 📄 Example Service YAML:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-backend-service
  annotations:
    cloud.google.com/backend-config: '{"default": "my-backendconfig"}'  # Link BackendConfig
spec:
  selector:
    app: my-backend        # Select Pods with this label
  ports:
    - port: 80
      targetPort: 8080     # Internal port your app listens on
      protocol: TCP
  type: LoadBalancer        # Expose service externally
```

### 🛡️ Step 3 (Optional): Set Up Cloud Armor Security Policy

To **secure your service** from potential threats,  
you can use **Google Cloud Armor** to add **security policies**.  

Cloud Armor protects against:
- DDoS attacks
- Bot traffic
- IP-based filtering

#### 📄 Example Cloud Armor Security Policy YAML:

```yaml
apiVersion: compute.googleapis.com/v1
kind: SecurityPolicy
metadata:
  name: my-cloud-armor-security-policy
spec:
  description: "Security Policy for GKE Load Balancer"
  rules:
    - action: "allow"
      match:
        versionedExpr: "SRC_IPS_V1"
        config:
          srcIpRanges: ["192.168.1.0/24", "10.0.0.0/8"]  # Allowed IP ranges
    - action: "deny"
      match:
        versionedExpr: "SRC_IPS_V1"
        config:
          srcIpRanges: ["0.0.0.0/0"]  # Block everyone else
```
#### Key Points:
- **Multiple Entries:** You can list multiple IP ranges by separating them with commas or putting each range on a new line in the srcIpRanges list.
- **CIDR Notation:** The IP ranges are provided in CIDR notation (e.g., 192.168.1.0/24 or 10.0.0.0/8), which specifies a block of IPs.
- **Allow/Deny Rules:** The allow rule lists the trusted IP ranges, and the deny rule blocks all others (using 0.0.0.0/0 to block all incoming IPs that aren't explicitly allowed).

# ExternalName Service

- An **ExternalName** service allows access to an **external service** (outside of the Kubernetes cluster) via a Kubernetes service name. 
- It maps the service name to an external **DNS name**, simplifying the process of accessing external services without hardcoding full URLs in your application.

Unlike other Kubernetes services, it doesn't proxy or load balance traffic. Instead, Kubernetes simply resolves the service name to the external DNS.

## When to Use ExternalName?

Use **ExternalName** when:
- You need to connect to external services (e.g., third-party APIs or services from other clusters).
- You want to simplify DNS management inside your cluster by using a service name that internally resolves to an external service.

## Benefits:
- Simplifies internal service calls to external services.
- Prevents hardcoding of external URLs in your application.
- Enables seamless integration with external services without modifying application code when switching between internal and external services.

## How Does It Work?

When defining an **ExternalName** service, Kubernetes sets up a DNS entry to resolve the service name to the external DNS. The service does not proxy traffic or manage endpoints. The pods in your cluster directly communicate with the external service.

### Example YAML:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payu-service
  namespace: default
spec:
  type: ExternalName
  externalName: api.payu.in
```
Now, your application can access PayU’s external API by using:

```plaintext
http://payu-service.default.svc.cluster.local
```
This resolves directly to api.payu.in.

## When Not to Use ExternalName?

- When the service is inside the Kubernetes cluster. In this case, use a regular `ClusterIP` service.
- If you need traffic proxying or load balancing within the cluster, use other service types like `ClusterIP`, `LoadBalancer`, or `NodePort`.

## Key Points:
- **Direct DNS resolution**: No proxying or load balancing; traffic goes directly to the external service.
- **Ideal for external services**: Use it to reference external APIs, databases, or services running outside the Kubernetes cluster.

## Example Use Cases:
- **External APIs** like PayU, Juspay, Stripe.
- **Services in other Kubernetes clusters**.
- **Accessing external databases** that are not hosted within the Kubernetes environment.

## Limitations:
- **No support for ports**: ExternalName does not define ports. The external service must handle this.
- **Not for internal services**: Use `ClusterIP` for internal Kubernetes services.

