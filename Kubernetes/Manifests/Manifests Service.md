Theme: [[Manifests]]

# Manifests Service

Internal to the cluster (default case):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <app>
  namespace: <ns>
spec:
  type: ClusterIP
  selector:
    app: <app>
  ports:
    - port: 80
      targetPort: 8080
```

Access from the machine, on Kind:

```yaml
spec:
  type: NodePort
  selector:
    app: <app>
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

On a real cloud, `type: LoadBalancer` creates a public IP.

For HTTP, prefer a ClusterIP behind an Ingress.

Check that the Service finds the pods:

```bash
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<app>
```

Empty list: the `selector` does not match the pod labels.
