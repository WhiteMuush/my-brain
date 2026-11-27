Theme: [[Helm]]

# Helm Velero

Backup of the cluster objects to S3 storage (MinIO, Ceph, OpenStack Swift in S3 mode...).

1. **Create a `velero` bucket and an access key on the S3 storage.**

2. **Create the credentials secret, outside the repository**:

   ```bash
   cat > credentials-velero <<'EOF'
   [default]
   aws_access_key_id = <key>
   aws_secret_access_key = <secret>
   EOF
   kubectl create namespace velero
   kubectl create secret generic velero-credentials -n velero --from-file=cloud=credentials-velero
   rm credentials-velero
   ```

3. **Write `helm/velero/values.yaml` (AWS plugin, which talks to any S3 storage)**:

   ```yaml
   initContainers:
     - name: velero-plugin-for-aws
       image: velero/velero-plugin-for-aws:<version>
       volumeMounts:
         - mountPath: /target
           name: plugins

   credentials:
     useSecret: true
     existingSecret: velero-credentials

   configuration:
     backupStorageLocation:
       - name: default
         provider: aws
         bucket: velero
         default: true
         config:
           region: <region or minio>
           s3ForcePathStyle: "true"
           s3Url: <S3 storage url>
     volumeSnapshotLocation: []
     # Also back up the volume contents, without a cloud snapshot
     defaultVolumesToFsBackup: true

   deployNodeAgent: true
   ```

4. **Install**:

   ```bash
   helm repo add vmware-tanzu https://vmware-tanzu.github.io/helm-charts
   helm repo update
   helm upgrade --install velero vmware-tanzu/velero \
     --version <version> \
     --namespace velero \
     --values helm/velero/values.yaml --wait
   ```

5. **Install the `velero` CLI** (archive at https://github.com/vmware-tanzu/velero/releases), then check that the storage is reachable:

   ```bash
   velero backup-location get          # Available expected
   ```

6. **Back up and restore**:

   ```bash
   velero backup create <name> --include-namespaces <ns> --wait
   velero backup describe <name> --details
   velero restore create --from-backup <name> --wait
   ```

7. **Schedule a daily backup kept for 7 days**:

   ```yaml
   apiVersion: velero.io/v1
   kind: Schedule
   metadata:
     name: daily
     namespace: velero
   spec:
     schedule: "30 2 * * *"
     template:
       includedNamespaces:
         - <ns>
       defaultVolumesToFsBackup: true
       ttl: 168h
   ```
