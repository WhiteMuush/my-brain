Theme: [[Docker]]

# Docker Debug

A method to find a failure in a Compose project.

> [!IMPORTANT]
> **Observe first, change afterwards.**

## The method

1. **Check the file.**

   ```bash
   docker compose config
   ```

   - Detects **YAML** errors.
   - Detects **indentation** errors.
   - Detects **missing variables**.

2. **Find the failing service.**

   ```bash
   docker compose ps -a
   ```

   - **`Restarting`**: the service crashes in a loop.
   - **`Exited (0)`**: normal stop.
   - **`Exited (other code)`**: error.
   - **`-a`**: also shows the stopped services.

3. **Read the service logs.**

   ```bash
   docker compose logs <service>
   ```

   - Read **everything**, not only the end.
   - The cause is often **further up** than the error.

4. **Look inside the container.**

   ```bash
   docker compose exec <service> sh
   ```

   - **`ls -ln /path`**: files and permissions.
   - **`id`**: user of the process.

5. **If the service crashes, go through a temporary container.**

   ```bash
   docker run --rm -v <project>_<volume>:/d alpine ls -ldn /d
   ```

   - Shows the **owner** of the volume data.

6. **Test the connection between services.**

   ```bash
   docker compose exec <service> nslookup <other_service>
   ```

   - A service is reached by its **name**.
   - You must use its **internal port**.

7. **Fix one thing only, then test again.**

## Common failures

### Port already in use

- **Symptom:** `port is already allocated`.
- **Cause:** two services publish the **same host port**.

> [!TIP]
> Change the **left-hand** port in `ports:`.

### nginx answers 403

- **Symptom:** `403 Forbidden`.
- **Cause:** the file lacks the **`r`** permission, or the folder lacks the **`x`** permission.

> [!TIP]
> **`chmod 755`** on the folder.
>
> **`chmod 644`** on the file.

### Default page instead of your own

- **Symptom:** nginx shows "Welcome to nginx".
- **Cause:** a **typo** in the volume's target path.

> [!WARNING]
> Docker shows **no error**.

> [!TIP]
> Check with `docker compose exec <service> ls`.

### Database crashing on permissions

- **Symptom:** `wrong ownership` or `Permission denied`.
- **Cause:** **`user:`** forced in `compose.yaml`.

> [!TIP]
> Remove `user:`.
>
> The official image **manages its own** user.

### A service cannot reach another one

- **Symptom:** the service name does not answer.
- **Cause:** the services are on **different networks**.

> [!TIP]
> Put them on the **same network**.

### Connection refused

- **Symptom:** the host answers, but the connection is refused.
- **Cause:** **internal port changed** (example: `PGPORT`).

> [!TIP]
> Keep the image's **default port**.

### Network still in use on `down`

- **Symptom:** `Resource is still in use`.
- **Cause:** **orphan container** after a service was renamed.

> [!TIP]
> `docker compose down --remove-orphans`

### Database variable ignored

- **Symptom:** `POSTGRES_USER` changes nothing.
- **Cause:** these variables are used **only if the volume is empty**.

> [!TIP]
> `docker compose down -v`

> [!CAUTION]
> This command **erases all the data**.
