Theme: [[Terraform]]

# Terraform Project Structure

1. **Create the tree**:

   ```
   terraform/
   ├── environments/
   │   └── dev/
   │       ├── versions.tf      versions and backend
   │       ├── providers.tf     provider configuration
   │       ├── main.tf          module calls
   │       ├── variables.tf
   │       ├── outputs.tf
   │       └── tests/dev.tftest.hcl
   └── modules/
       └── network/
           ├── main.tf
           ├── variables.tf
           ├── outputs.tf
           └── tests/network.tftest.hcl
   ```

2. **Pin the versions in `versions.tf`**:

   ```hcl
   terraform {
     required_version = ">= 1.9"

     required_providers {
       <name> = {
         source  = "<namespace>/<name>"
         version = "~> 5.0"
       }
     }
   }
   ```

3. **Set common tags in `main.tf`**:

   ```hcl
   locals {
     common_tags = {
       project     = "<project>"
       environment = "dev"
       managed_by  = "terraform"
     }
   }
   ```

4. **Create the `.gitignore`**:

   ```
   .terraform/
   *.tfstate
   *.tfstate.*
   *.tfvars
   *.tfplan
   tfplan.bin
   .env
   crash.log
   override.tf
   *_override.tf
   ```

5. **Commit `.terraform.lock.hcl`: it pins the exact provider versions.**

6. **Run `terraform init` from `environments/dev`.**
