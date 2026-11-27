Theme: [[Helm]]

# Helm kube-prometheus-stack

Prometheus, Alertmanager and Grafana in a single release.

1. **Add the repository**:

   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update
   helm search repo prometheus-community/kube-prometheus-stack --versions | head -3
   ```

2. **Write `helm/kube-prometheus-stack/values.yaml`**:

   ```yaml
   prometheus:
     prometheusSpec:
       # Read every ServiceMonitor and rule in the cluster, not only the release's own
       serviceMonitorSelectorNilUsesHelmValues: false
       podMonitorSelectorNilUsesHelmValues: false
       ruleSelectorNilUsesHelmValues: false
       retention: 7d
       storageSpec:
         volumeClaimTemplate:
           spec:
             accessModes: ["ReadWriteOnce"]
             resources:
               requests:
                 storage: 10Gi

   alertmanager:
     alertmanagerSpec:
       storage:
         volumeClaimTemplate:
           spec:
             accessModes: ["ReadWriteOnce"]
             resources:
               requests:
                 storage: 2Gi
   ```

3. **Install**:

   ```bash
   helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
     --version <version> \
     --namespace monitoring --create-namespace \
     --values helm/kube-prometheus-stack/values.yaml --wait
   ```

4. **Get the Grafana admin password**:

   ```bash
   kubectl get secret -n monitoring kube-prometheus-stack-grafana \
     -o jsonpath='{.data.admin-password}' | base64 -d; echo
   ```

5. **Open Grafana and Prometheus**:

   ```bash
   kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
   kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
   ```
