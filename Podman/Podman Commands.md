Theme: [[Podman]]

# Podman Commands

1. **Install (Debian and Ubuntu)**:

   ```bash
   sudo apt-get install -y podman
   podman info | grep -i rootless          # rootless: true expected as a normal user
   ```

2. **The commands are Docker's, without a daemon or sudo**:

   ```bash
   podman build -t <image>:<tag> .
   podman run -d --name <name> -p 8080:8080 <image>:<tag>
   podman ps -a
   podman logs -f <name>
   podman exec -it <name> sh
   podman stop <name> && podman rm <name>
   podman images
   podman system prune
   ```

3. **Always write the full image name, otherwise Podman asks which registry to use**:

   ```bash
   podman pull docker.io/library/nginx:<version>-alpine
   ```

4. **In rootless mode, a port below 1024 is refused**: publish on `8080`, not on `80`.

5. **A volume mounted from the host on an SELinux system needs `:Z`**:

   ```bash
   podman run -v ./data:/data:Z <image>:<tag>
   ```

6. **Group containers in a pod, like Kubernetes**:

   ```bash
   podman pod create --name <pod> -p 8080:8080
   podman run -d --pod <pod> --name app <image>:<tag>
   podman run -d --pod <pod> --name db docker.io/library/postgres:<version>-alpine
   ```

7. **Go from a Podman pod to Kubernetes YAML, and back**:

   ```bash
   podman kube generate <pod> > pod.yaml
   podman kube play pod.yaml
   podman kube down pod.yaml
   ```
