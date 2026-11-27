Theme: [[Docker]]

# Docker Compose

1. **Write `compose.yaml`**:

   ```yaml
   name: <project>

   services:
     api:
       build: .
       image: <image>:${APP_VERSION:-dev}
       restart: unless-stopped
       ports:
         - "127.0.0.1:8080:8080"
       environment:
         DB_HOST: db
         DB_PASSWORD: ${DB_PASSWORD}
       depends_on:
         db:
           condition: service_healthy
       read_only: true
       tmpfs:
         - /tmp
       cap_drop:
         - ALL
       security_opt:
         - no-new-privileges:true
       deploy:
         resources:
           limits:
             cpus: "0.50"
             memory: 256M
       networks:
         - app-net

     db:
       image: postgres:<version>-alpine
       restart: unless-stopped
       environment:
         POSTGRES_PASSWORD: ${DB_PASSWORD}
       volumes:
         - db-data:/var/lib/postgresql/data
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U postgres"]
         interval: 10s
         timeout: 5s
         retries: 5
       networks:
         - app-net

   volumes:
     db-data:

   networks:
     app-net:
   ```

2. **Put the secrets in `.env`, added to the `.gitignore`, and commit a `.env.example` without values.**

3. **Commands**:

   ```bash
   docker compose config                # check the file and the variables
   docker compose up -d --build
   docker compose ps
   docker compose logs -f api
   docker compose exec api sh
   docker compose down                  # keeps the volumes
   docker compose down -v               # also deletes the volumes
   ```

   > [!CAUTION]
   > `docker compose down -v` **erases the data** in the volumes.

4. **In development, rebuild on every change**:

   ```yaml
   services:
     api:
       develop:
         watch:
           - path: .
             action: rebuild
   ```

   ```bash
   docker compose watch
   ```
