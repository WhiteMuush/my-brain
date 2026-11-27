Theme: [[Helm]]

# Helm Traefik

Ingress controller.

Replaces ingress-nginx, retired by Kubernetes in March 2026.

1. **Check the latest version**:

   ```bash
   helm show chart oci://ghcr.io/traefik/helm/traefik | grep '^version'
   ```

2. **Write `helm/traefik/values.yaml`**:

   ```yaml
   deployment:
     replicas: 1

   resources:
     requests:
       cpu: 50m
       memory: 64Mi
     limits:
       memory: 256Mi

   ingressClass:
     enabled: true
     isDefaultClass: true

   ports:
     web:
       http:
         redirections:
           entryPoint:
             to: websecure
             scheme: https
             permanent: true

   ingressRoute:
     dashboard:
       # Only on the internal entry point, reachable through port-forward
       enabled: true
   ```

3. **Install**:

   ```bash
   helm upgrade --install traefik oci://ghcr.io/traefik/helm/traefik \
     --version <version> \
     --namespace traefik --create-namespace \
     --values helm/traefik/values.yaml --wait
   ```

4. **Check**:

   ```bash
   kubectl get pods,svc -n traefik
   kubectl get ingressclass
   ```

5. **Open the dashboard**:

   ```bash
   kubectl port-forward -n traefik deploy/traefik 9000:8080
   ```

   Then http://localhost:9000/dashboard/
