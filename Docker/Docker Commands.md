Theme: [[Docker]]

# Docker Commands

1. **Install from the official repository (Debian; on Ubuntu, replace `debian` with `ubuntu`)**:

   ```bash
   sudo apt-get update
   sudo apt-get install -y ca-certificates curl
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
     | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt-get update
   sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

2. **Use Docker without sudo (the `docker` group is equivalent to root on the machine)**:

   ```bash
   sudo usermod -aG docker "$USER"
   newgrp docker
   ```

3. **Everyday commands**:

   ```bash
   # Images
   docker build -t <image>:<tag> .
   docker images
   docker history <image>:<tag>            # layers and commands of the image
   docker rmi <image>:<tag>

   # Containers
   docker run -d --name <name> -p 127.0.0.1:8080:8080 <image>:<tag>
   docker ps -a
   docker logs -f <name>
   docker exec -it <name> sh
   docker inspect <name>
   docker stats
   docker stop <name> && docker rm <name>

   # Registry
   docker login <registry>
   docker tag <image>:<tag> <registry>/<project>/<image>:<tag>
   docker push <registry>/<project>/<image>:<tag>

   # Cleanup
   docker system df
   docker system prune                     # stopped containers, networks and dangling images
   ```
