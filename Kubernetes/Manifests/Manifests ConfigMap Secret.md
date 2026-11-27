Theme: [[Manifests]]

# Manifests ConfigMap Secret

1. **Create the ConfigMap (non-sensitive settings)**:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: <app>-config
     namespace: <ns>
   data:
     LOG_LEVEL: info
     DB_HOST: postgres
   ```

2. **Create the Secret from the command line, never as committed YAML**:

   ```bash
   kubectl create secret generic <app>-secret -n <ns> \
     --from-literal=DB_PASSWORD='<secret>'
   kubectl create secret generic <app>-secret -n <ns> --from-env-file=.env
   ```

3. **Inject them as environment variables**:

   ```yaml
   containers:
     - name: <app>
       envFrom:
         - configMapRef:
             name: <app>-config
         - secretRef:
             name: <app>-secret
   ```

4. **Or mount them as files**:

   ```yaml
   containers:
     - name: <app>
       volumeMounts:
         - name: config
           mountPath: /etc/<app>
           readOnly: true
   volumes:
     - name: config
       configMap:
         name: <app>-config
   ```

5. **Read a secret back**:

   ```bash
   kubectl get secret <app>-secret -n <ns> -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
   ```

6. **After a change, restart the pods (variables do not reload on their own)**:

   ```bash
   kubectl rollout restart deploy/<app> -n <ns>
   ```

A Secret is only base64 encoded, not encrypted.
