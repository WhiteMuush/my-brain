Theme: [[Terraform]]

# Terraform State GitLab

1. **Create a GitLab Personal Access Token with the `api` scope (`read_api` is not enough).**

2. **Declare an empty backend in `versions.tf`**:

   ```hcl
   terraform {
     backend "http" {}
   }
   ```

3. **Export the configuration (URL-encoded project path, `/` becomes `%2F`)**:

   ```bash
   STATE_URL="https://gitlab.com/api/v4/projects/<group>%2F<project>/terraform/state/<state-name>"
   export TF_HTTP_ADDRESS="$STATE_URL"
   export TF_HTTP_LOCK_ADDRESS="$STATE_URL/lock"
   export TF_HTTP_UNLOCK_ADDRESS="$STATE_URL/lock"
   export TF_HTTP_LOCK_METHOD="POST"
   export TF_HTTP_UNLOCK_METHOD="DELETE"
   export TF_HTTP_USERNAME="<GitLab user>"
   export TF_HTTP_PASSWORD="<token>"
   export TF_HTTP_RETRY_WAIT_MIN="5"
   ```

4. **Check the token before the init**:

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -u "$TF_HTTP_USERNAME:$TF_HTTP_PASSWORD" "$STATE_URL"
   ```

   `200`: a state exists.
   `404`: no state yet.
   `401`: user or token rejected.

5. **Run `terraform init`, or `terraform init -migrate-state` if a local `terraform.tfstate` exists.**

6. Check in GitLab: **Operate > Terraform states**.

7. **In CI, no token to store**:

   ```yaml
   variables:
     TF_HTTP_USERNAME: gitlab-ci-token
     TF_HTTP_PASSWORD: $CI_JOB_TOKEN
   ```

8. **If an interrupted run leaves a lock, check that nobody is applying, then**:

   ```bash
   terraform force-unlock <lock-id>
   ```
