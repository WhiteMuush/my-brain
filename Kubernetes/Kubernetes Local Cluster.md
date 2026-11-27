Theme: [[Kubernetes]]

# Kubernetes Local Cluster

1. **Install Kind** (versions at https://github.com/kubernetes-sigs/kind/releases):

   ```bash
   curl -Lo ./kind https://kind.sigs.k8s.io/dl/<version>/kind-linux-amd64
   sudo install -m 0755 kind /usr/local/bin/kind
   ```

2. **Write `kind-config.yaml`**:

   ```yaml
   kind: Cluster
   apiVersion: kind.x-k8s.io/v1alpha4
   name: lab
   nodes:
     - role: control-plane
       extraPortMappings:
         # localhost:8080 to the Service's nodePort 30080
         - containerPort: 30080
           hostPort: 8080
           protocol: TCP
     - role: worker
     - role: worker
   ```

3. **Create the cluster**:

   ```bash
   kind create cluster --config kind-config.yaml
   kubectl get nodes
   ```

4. **Load a locally built image, without a registry**:

   ```bash
   kind load docker-image <image>:<tag> --name lab
   ```

5. **Expose an app**: a `NodePort` Service on port `30080`, then http://localhost:8080.
   A `LoadBalancer` Service stays `<pending>` on Kind, since there is no cloud behind it.

6. **Stop and restart without losing anything**:

   ```bash
   docker stop lab-control-plane lab-worker lab-worker2
   docker start lab-control-plane lab-worker lab-worker2
   kubectl wait --for=condition=Ready node --all --timeout=90s
   ```

7. **Delete**:

   ```bash
   kind delete cluster --name lab
   ```
