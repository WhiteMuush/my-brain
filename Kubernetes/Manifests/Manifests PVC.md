Theme: [[Manifests]]

# Manifests PVC

1. **List the available storage classes**:

   ```bash
   kubectl get storageclass
   ```

2. **Create the PVC**:

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: <app>-data
     namespace: <ns>
   spec:
     accessModes:
       - ReadWriteOnce
     storageClassName: <class>
     resources:
       requests:
         storage: 10Gi
   ```

3. **Mount it in the Deployment**:

   ```yaml
   spec:
     securityContext:
       fsGroup: 10001
     containers:
       - name: <app>
         volumeMounts:
           - name: data
             mountPath: /data
     volumes:
       - name: data
         persistentVolumeClaim:
           claimName: <app>-data
   ```

4. **Check**:

   ```bash
   kubectl get pvc -n <ns>                  # Bound expected
   kubectl describe pvc <app>-data -n <ns>  # if Pending, the cause is in the Events
   kubectl exec -n <ns> deploy/<app> -- df -h /data
   ```

- `ReadWriteOnce`: a single **node** at a time.
  `ReadWriteMany` needs network storage (NFS).
- `reclaimPolicy: Delete` by default: deleting the PVC deletes the data.
- `fsGroup` gives the volume to the container's non-root user.
