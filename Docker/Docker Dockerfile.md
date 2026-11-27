Theme: [[Docker]]

# Docker Dockerfile

1. **Write the `Dockerfile` in two stages (Go example)**:

   ```dockerfile
   # syntax=docker/dockerfile:1

   # Build
   FROM golang:<version>-alpine AS builder
   WORKDIR /src
   # Dependencies first: this layer stays cached as long as go.mod does not change
   COPY go.mod go.sum ./
   RUN go mod download
   COPY . .
   RUN CGO_ENABLED=0 go build -o /out/app .

   # Runtime: only the binary
   FROM alpine:<version> AS runtime
   RUN addgroup -S app && adduser -S -H app -G app
   COPY --from=builder --chown=app:app /out/app /usr/local/bin/app
   USER app
   EXPOSE 8080
   HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
     CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
   ENTRYPOINT ["app"]
   ```

   For a static binary, `gcr.io/distroless/static-debian12` as runtime: no shell, minimal surface (and no `HEALTHCHECK` with wget).

2. **Write the `.dockerignore`**:

   ```
   .git
   .env
   .env.*
   *.pem
   *.key
   .ssh
   **/*.log
   Dockerfile
   *.md
   ```

3. **A secret needed at build time goes through a mount, never through `ARG` or `ENV`**:

   ```dockerfile
   RUN --mount=type=secret,id=token TOKEN="$(cat /run/secrets/token)" ./fetch-deps.sh
   ```

   ```bash
   docker build --secret id=token,src=./token.txt -t <image>:<tag> .
   ```

4. **Build, then scan before pushing**:

   ```bash
   docker build -t <image>:<tag> .
   trivy image --severity HIGH,CRITICAL --exit-code 1 <image>:<tag>
   ```

5. **Check**:

   ```bash
   docker run --rm <image>:<tag> id          # must not be uid=0
   docker images <image>                     # size
   docker history <image>:<tag>              # no secret in the layers
   ```

Rules: pinned base image version (never `latest`), non-root `USER`, `HEALTHCHECK`, `.dockerignore` always present.
