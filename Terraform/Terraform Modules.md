Theme: [[Terraform]]

# Terraform Modules

1. **Create `modules/<name>/` with `main.tf`, `variables.tf` and `outputs.tf`.**

2. **Type every variable and validate what is known in advance**:

   ```hcl
   variable "name_prefix" {
     description = "Naming prefix for the resources."
     type        = string
   }

   variable "subnet_prefix" {
     description = "Subnet range."
     type        = string
     default     = "10.0.1.0/24"

     validation {
       condition     = can(cidrhost(var.subnet_prefix, 0))
       error_message = "subnet_prefix must be a valid CIDR."
     }
   }

   variable "tags" {
     type    = map(string)
     default = {}
   }
   ```

3. **Expose what the caller needs in `outputs.tf`**:

   ```hcl
   output "subnet_id" {
     value = <resource>.this.id
   }
   ```

4. **Call the module from the environment**:

   ```hcl
   module "network" {
     source = "../../modules/network"

     name_prefix = var.name_prefix
     tags        = local.common_tags
   }
   ```

5. **Write the test `modules/<name>/tests/<name>.tftest.hcl`**, without creating anything thanks to the mock provider:

   ```hcl
   mock_provider "<provider name>" {}

   variables {
     name_prefix = "test"
   }

   run "names_follow_prefix" {
     command = plan

     assert {
       condition     = <resource>.this.name == "net-test"
       error_message = "The name must be net-<name_prefix>."
     }
   }

   run "rejects_invalid_subnet_prefix" {
     command = plan

     variables {
       subnet_prefix = "not-a-cidr"
     }

     expect_failures = [var.subnet_prefix]
   }
   ```

6. **Run the test from the module folder**:

   ```bash
   terraform init -backend=false
   terraform test
   ```
