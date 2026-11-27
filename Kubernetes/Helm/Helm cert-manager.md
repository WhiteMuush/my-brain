Theme: [[Helm]]

# Helm cert-manager

1. **Check the latest version**:

   ```bash
   helm show chart oci://quay.io/jetstack/charts/cert-manager | grep '^version'
   ```

2. **Write `helm/cert-manager/values.yaml`**:

   ```yaml
   crds:
     enabled: true
     # Keep the CRDs and certificates if the release is uninstalled
     keep: true

   resources:
     requests:
       cpu: 10m
       memory: 64Mi
     limits:
       memory: 256Mi
   ```

3. **Install**:

   ```bash
   helm upgrade --install cert-manager oci://quay.io/jetstack/charts/cert-manager \
     --version <version> \
     --namespace cert-manager --create-namespace \
     --values helm/cert-manager/values.yaml --wait
   ```

4. **Create the Let's Encrypt issuer**:

   ```yaml
   apiVersion: cert-manager.io/v1
   kind: ClusterIssuer
   metadata:
     name: letsencrypt
   spec:
     acme:
       server: https://acme-v02.api.letsencrypt.org/directory
       email: <email>
       privateKeySecretRef:
         name: letsencrypt-account
       solvers:
         - http01:
             ingress:
               ingressClassName: traefik
   ```

   For a test without a public domain, a self-signed issuer:

   ```yaml
   apiVersion: cert-manager.io/v1
   kind: ClusterIssuer
   metadata:
     name: selfsigned
   spec:
     selfSigned: {}
   ```

5. **Request a certificate**: add `cert-manager.io/cluster-issuer: letsencrypt` on the Ingress.

6. **Check**:

   ```bash
   kubectl get clusterissuer
   kubectl get certificate -A
   kubectl describe certificate <name> -n <ns>
   ```
