Theme: [[Kubernetes]]

# Kubernetes Commands

## Install kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

## Context

> [!IMPORTANT]
> **Always check the context** before a destructive command.

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context>
kubectl config set-context --current --namespace=<ns>
```

## Read

```bash
kubectl get nodes
kubectl get all -n <ns>
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>              # the Events say why it is stuck
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl top pods -n <ns>                        # needs metrics-server
```

## Logs and access

```bash
kubectl logs -n <ns> deploy/<name> -f
kubectl logs -n <ns> <pod> --previous           # logs of the container that crashed
kubectl exec -it -n <ns> deploy/<name> -- sh
kubectl port-forward -n <ns> svc/<service> 8080:80
```

## Apply

```bash
kubectl apply -f <file or folder>
kubectl diff -f <file>                          # see before applying
kubectl delete -f <file>
```

## Deployments

```bash
kubectl rollout status deploy/<name> -n <ns>
kubectl rollout restart deploy/<name> -n <ns>
kubectl rollout undo deploy/<name> -n <ns>
kubectl scale deploy/<name> -n <ns> --replicas=3
kubectl wait --for=condition=Available deploy/<name> -n <ns> --timeout=120s
```

## Generate a starter YAML without creating anything

```bash
kubectl create deployment <name> --image=<image>:<tag> --dry-run=client -o yaml
```
