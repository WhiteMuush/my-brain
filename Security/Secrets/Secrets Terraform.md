Theme: [[Secrets]]

# Secrets Terraform

1. **Declare the sensitive variable, without a `default`**:

   ```hcl
   variable "db_password" {
     type      = string
     sensitive = true
   }
   ```

2. **Pass it through the environment**:

   ```bash
   export TF_VAR_db_password='<secret>'
   ```

3. **Also mark the output that contains it**:

   ```hcl
   output "connection_string" {
     value     = <resource>.connection_string
     sensitive = true
   }
   ```

4. **Add to the `.gitignore`**:

   ```
   .terraform/
   *.tfstate
   *.tfstate.*
   *.tfvars
   *.tfplan
   tfplan.bin
   .env
   ```

5. **Keep the state in a remote backend with restricted access, for example the GitLab state.**
   `sensitive` hides the display, but **the state keeps the values in plain text**.

6. **If a secret file is already tracked by Git**:

   ```bash
   git rm --cached <file>
   git commit -m "Stop tracking <file>"
   ```

   Then change the secret: it stays in the history.
