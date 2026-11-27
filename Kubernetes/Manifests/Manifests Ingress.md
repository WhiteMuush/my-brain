Theme: [[Manifests]]

# Manifests Ingress

Prerequisites: Traefik and cert-manager installed with Helm.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <app>
  namespace: <ns>
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - <domain>
      secretName: <app>-tls
  rules:
    - host: <domain>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <app>
                port:
                  number: 80
```

Check:

```bash
kubectl get ingress -n <ns>
kubectl get certificate -n <ns>          # READY must turn True
curl -I https://<domain>
```
