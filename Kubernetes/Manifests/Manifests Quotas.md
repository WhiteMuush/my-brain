Theme: [[Manifests]]

# Manifests Quotas

1. **Defaults and bounds for each container in the namespace**:

   ```yaml
   apiVersion: v1
   kind: LimitRange
   metadata:
     name: limits
     namespace: <ns>
   spec:
     limits:
       - type: Container
         default:            # limit if the container does not declare one
           cpu: 200m
           memory: 128Mi
         defaultRequest:     # request if the container does not declare one
           cpu: 50m
           memory: 64Mi
         max:
           cpu: "1"
           memory: 512Mi
         min:
           cpu: 10m
           memory: 32Mi
   ```

2. **Total cap for the namespace**:

   ```yaml
   apiVersion: v1
   kind: ResourceQuota
   metadata:
     name: quota
     namespace: <ns>
   spec:
     hard:
       requests.cpu: "1"
       requests.memory: 1Gi
       limits.cpu: "3"
       limits.memory: 2Gi
       pods: "12"
   ```

3. **Check the usage**:

   ```bash
   kubectl describe resourcequota quota -n <ns>
   kubectl describe limitrange limits -n <ns>
   ```

- The quota **refuses to create** one pod too many, it does not kill anything already running.
- Leave headroom in `pods` for the extra pods during a rolling update.
