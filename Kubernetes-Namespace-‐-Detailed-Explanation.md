<h2>What is a Namespace in Kubernetes?</h2>
<p><strong>Namespace</strong> is like a <strong>folder</strong> inside Kubernetes where you group your resources (like pods, services, deployments) separately.</p>
<ul>
<li>
<p>It helps <strong>organize</strong> and <strong>isolate</strong> resources.</p>
</li>
<li>
<p>It allows <strong>multi-team</strong> or <strong>multi-project</strong> use inside the same Kubernetes cluster.</p>
</li>
<li>
<p>It provides <strong>scope</strong> for names: pod names, service names can be the same if they are in different namespaces.</p>
</li>
</ul>
<hr>
<h2>Why do we need Namespace?</h2>
<ul>
<li>
<p><strong>Separation:</strong> Different teams or projects can have their own isolated environments.</p>
</li>
<li>
<p><strong>Avoid Name Clashes:</strong> Two teams can both have a <code inline="">frontend</code> service without conflict.</p>
</li>
<li>
<p><strong>Resource Control:</strong> You can apply <strong>resource quotas</strong> (like CPU/Memory limits) on a namespace.</p>
</li>
<li>
<p><strong>Security &amp; Access Control:</strong> Different users can be given permissions to only their namespace.</p>
</li>
<li>
<p><strong>Better Management:</strong> Easier to organize and manage hundreds or thousands of resources.</p>
</li>
</ul>
<hr>
<h2>How Kubernetes treats Namespaces</h2>
<ul>
<li>
<p>Some resources <strong>are namespaced</strong> (e.g., Pods, Services, Deployments).</p>
</li>
<li>
<p>Some resources <strong>are not namespaced</strong> (e.g., Nodes, PersistentVolumes).</p>
</li>
</ul>
<p><strong>Namespaced resources</strong> must belong to one namespace.</p>
<hr>
<h2>Example - Creating a Pod in a Namespace</h2>
<pre><code class="language-yaml">apiVersion: v1
kind: Pod
metadata:
  name: mypod
  namespace: dev
spec:
  containers:
    - name: mycontainer
      image: nginx
</code></pre>
<p>In this example, pod <code inline="">mypod</code> will be created inside the <code inline="">dev</code> namespace.
If you don't specify a namespace, it will be created inside the <strong>default</strong> namespace.</p>
<hr>
<h2>Default Namespaces in Kubernetes</h2>

Namespace | Purpose
-- | --
default | Default namespace for user-created resources.
kube-system | Kubernetes system components (e.g., kube-dns, kube-proxy).
kube-public | Publicly readable resources (rarely used).
kube-node-lease | Used for node heartbeats to improve performance.


<hr>
<h2>Practical Example</h2>
<h3>Step 1: Create a Namespace</h3>
<pre><code class="language-bash">kubectl create namespace test-env
</code></pre>
<h3>Step 2: Create a Pod YAML</h3>
<pre><code class="language-yaml">apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: test-env
spec:
  containers:
    - name: nginx
      image: nginx
</code></pre>
<h3>Step 3: Deploy the Pod</h3>
<pre><code class="language-bash">kubectl apply -f nginx-pod.yaml
</code></pre>
<h3>Step 4: Check Pod in Namespace</h3>
<pre><code class="language-bash">kubectl get pods -n test-env
</code></pre>
<hr>
<h2>Advanced Usage</h2>
<ul>
<li>
<p><strong>Network Policies:</strong> Restrict network communication between namespaces.</p>
</li>
<li>
<p><strong>Resource Quotas:</strong> Limit CPU, memory, storage usage per namespace.</p>
</li>
<li>
<p><strong>Role-Based Access Control (RBAC):</strong> Control who can access what in a namespace.</p>
</li>
</ul>
<p>Example ResourceQuota YAML:</p>
<pre><code class="language-yaml">apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu-limit
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 4Gi
    limits.cpu: "4"
    limits.memory: 8Gi
</code></pre>
<hr>
<h2>In Simple Words</h2>
<blockquote>
<p><strong>"Namespace is like a virtual boundary inside a Kubernetes cluster, so that teams, apps, and resources don't collide and can live peacefully without fighting for names or resources."</strong></p>
</blockquote></body></html>