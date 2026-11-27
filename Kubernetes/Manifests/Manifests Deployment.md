Theme: [[Manifests]]

# Manifests Deployment

A Deployment is what tells Kubernetes: "always keep 3 copies of my app running for me".
If a pod dies, it starts a new one.

If you change the image, it replaces the pods one by one.

1. **Write `deployment.yaml`**:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: <app>
     namespace: <ns>
   spec:
     replicas: 3
     strategy:
       type: RollingUpdate
       rollingUpdate:
         maxSurge: 1
         maxUnavailable: 0
     selector:
       matchLabels:
         app: <app>
     template:
       metadata:
         labels:
           app: <app>
       spec:
         securityContext:
           runAsNonRoot: true
           runAsUser: 10001
           fsGroup: 10001
           seccompProfile:
             type: RuntimeDefault
         topologySpreadConstraints:
           - maxSkew: 1
             topologyKey: kubernetes.io/hostname
             whenUnsatisfiable: ScheduleAnyway
             labelSelector:
               matchLabels:
                 app: <app>
         containers:
           - name: <app>
             image: <image>:<pinned tag>
             ports:
               - containerPort: 8080
             resources:
               requests:
                 cpu: 50m
                 memory: 64Mi
               limits:
                 memory: 128Mi
             securityContext:
               allowPrivilegeEscalation: false
               readOnlyRootFilesystem: true
               capabilities:
                 drop: ["ALL"]
             startupProbe:
               httpGet:
                 path: /healthz
                 port: 8080
               periodSeconds: 5
               failureThreshold: 30
             readinessProbe:
               httpGet:
                 path: /healthz
                 port: 8080
               periodSeconds: 10
             livenessProbe:
               httpGet:
                 path: /healthz
                 port: 8080
               periodSeconds: 10
               failureThreshold: 3
   ```

2. **What each block does**:

   **The update**
   - **`replicas: 3`**: the number of copies of your app.
     If one goes down, two are left to answer.
   - **`maxSurge: 1`**: during an update, Kubernetes can create 1 extra pod before removing an old one.
   - **`maxUnavailable: 0`**: it never removes an old pod before the new one is ready.
     Result: zero downtime.

   **The link between the Deployment and its pods**
   - `selector.matchLabels` and `template.metadata.labels`: this is the label that ties the Deployment to its pods.
     Both must be **identical**, otherwise Kubernetes rejects the file.

   **Pod security**
   - `runAsNonRoot` and `runAsUser: 10001`: the app runs as a normal user, not root.
     If someone hacks it, they do not get full power.
   - **`fsGroup: 10001`**: mounted volumes belong to this group, so the app can write to them even without being root.
   - **`seccompProfile: RuntimeDefault`**: blocks the dangerous system calls a normal app never needs.

   **Spreading over the machines**
   - **`topologySpreadConstraints`**: tries to put the pods on different nodes.
     If a node goes down, you do not lose all your copies at once.
   - **`whenUnsatisfiable: ScheduleAnyway`**: if that is not possible (not enough nodes), it places them anyway instead of blocking.

   **The image**
   - **`image`**: always a pinned tag like `1.4.2`, never `latest`.
     With `latest`, you do not know which version is really running.

   **Resources**
   - **`requests`**: what Kubernetes **reserves** for the pod.
     It uses this to choose which node to place it on.
   - **`limits.memory`**: the maximum RAM. Beyond it, the pod is killed (`OOMKilled` error).
   - No `limits.cpu`: on purpose.
     A CPU limit slows the app down even when the machine has free CPU.
   - `50m` = 5% of a core.
     `64Mi` = 64 MB.

   **Container security**
   - **`allowPrivilegeEscalation: false`**: the app cannot become root along the way.
   - **`readOnlyRootFilesystem: true`**: nobody can modify the container's files.
     If the app must write to `/tmp`, mount an `emptyDir` volume on it.
   - **`capabilities.drop: ALL`**: removes all special Linux privileges (opening port 80, changing the clock...).
     A web app does not need them.

   **Probes**
   - **`startupProbe`**: "has the app finished starting?".
     Here, it has 30 × 5 s = 2 min 30 to start.
     The two other probes wait until it answers.
   - **`readinessProbe`**: "can it receive traffic?".
     If not, the Service stops sending it requests, without killing it.
   - **`livenessProbe`**: "has it crashed?".
     After 3 failures in a row, Kubernetes restarts the container.
   - No `/healthz` URL in your app: replace `httpGet` with `tcpSocket: { port: 8080 }`, which only checks that the port answers.

3. **Apply and follow the rollout**:

   ```bash
   kubectl apply -f deployment.yaml
   kubectl rollout status deploy/<app> -n <ns>
   ```

   `rollout status` waits until all the pods are ready, and tells you if something is stuck.

4. **Tune the resources with the real usage**:

   ```bash
   kubectl top pods -n <ns>
   ```

   Set the `requests` a little above normal usage, and the memory limit at about 2 times that.
