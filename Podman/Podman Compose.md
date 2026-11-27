Theme: [[Podman]]

# Podman Compose

1. **Install**:

   ```bash
   sudo apt-get install -y podman-compose
   ```

2. **Reuse the same `compose.yaml` as Docker, with full image names**:

   ```yaml
   services:
     db:
       image: docker.io/library/postgres:<version>-alpine
   ```

3. **Run**:

   ```bash
   podman compose up -d
   podman compose ps
   podman compose logs -f
   podman compose down
   ```

4. **Host ports above 1024 in rootless mode (`8080:80`, not `80:80`).**

5. **If a service must start with the machine, use systemd and Quadlet instead.**
