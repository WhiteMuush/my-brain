Theme: [[Podman]]

# Podman systemd

Start a container at boot with Quadlet, without a daemon.

1. **Create the user units folder**:

   ```bash
   mkdir -p ~/.config/containers/systemd
   ```

2. **Write `~/.config/containers/systemd/<app>.container`**:

   ```ini
   [Unit]
   Description=<app>

   [Container]
   Image=docker.io/library/nginx:<version>-alpine
   PublishPort=8080:80
   Volume=<app>-data:/data
   Environment=LOG_LEVEL=info
   # Automatic image update with podman auto-update
   AutoUpdate=registry

   [Service]
   Restart=always

   [Install]
   WantedBy=default.target
   ```

3. **Generate and start the service**:

   ```bash
   systemctl --user daemon-reload
   systemctl --user start <app>.service
   systemctl --user status <app>.service
   ```

4. **Keep the user's services running without an open session**:

   ```bash
   sudo loginctl enable-linger "$USER"
   ```

5. **Logs**:

   ```bash
   journalctl --user -u <app>.service -f
   ```

6. **For a system service** (root), put the file in `/etc/containers/systemd/` and use `sudo systemctl` without `--user`.
