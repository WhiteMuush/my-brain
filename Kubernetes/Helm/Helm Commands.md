Theme: [[Helm]]

# Helm Commands

1. **Install Helm from the official archive**, with checksum verification (versions at https://github.com/helm/helm/releases):

   ```bash
   V=<version, e.g. v4.x.y>
   curl -fsSLO "https://get.helm.sh/helm-${V}-linux-amd64.tar.gz"
   curl -fsSLO "https://get.helm.sh/helm-${V}-linux-amd64.tar.gz.sha256sum"
   sha256sum -c "helm-${V}-linux-amd64.tar.gz.sha256sum"
   tar -xzf "helm-${V}-linux-amd64.tar.gz"
   sudo install -m 0755 linux-amd64/helm /usr/local/bin/helm
   ```

2. **Everyday commands**:

   ```bash
   # Classic repositories
   helm repo add <name> <url>
   helm repo update
   helm search repo <chart> --versions | head

   # OCI charts: check the latest version
   helm show chart oci://<registry>/<chart> | grep '^version'

   # Read the possible values of a chart
   helm show values <repo>/<chart> > values-default.yaml

   # Install or upgrade, always with a pinned version
   helm upgrade --install <release> <repo>/<chart> \
     --version <version> \
     --namespace <ns> --create-namespace \
     --values values.yaml \
     --wait

   # See the rendered output without installing anything
   helm template <release> <repo>/<chart> --version <version> --values values.yaml

   # Follow up
   helm list -A
   helm status <release> -n <ns>
   helm get values <release> -n <ns>
   helm history <release> -n <ns>

   # Roll back, uninstall
   helm rollback <release> <revision> -n <ns>
   helm uninstall <release> -n <ns>
   ```

3. **Store each release in the project**:

   ```
   helm/<release>/values.yaml     only the changed values
   ```
