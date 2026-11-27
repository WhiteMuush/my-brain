Theme: [[Terraform]]

# Terraform Commands

## Start

```bash
terraform init                       # providers + backend
terraform init -reconfigure          # after a backend change
terraform init -migrate-state        # copy a local state to the backend
terraform init -backend=false        # validate without backend access
```

## Check

```bash
terraform fmt -recursive             # format
terraform fmt -check -recursive      # fails if badly formatted (CI)
terraform validate                   # syntax and types, no cloud
terraform test                       # runs the tests/*.tftest.hcl files
```

## Deploy

```bash
terraform plan -out=tfplan.bin       # compute and save the plan
terraform apply tfplan.bin           # apply exactly the reviewed plan
terraform destroy                    # delete everything
```

## Read

```bash
terraform output                     # all outputs
terraform output -raw public_ip      # one raw output, for a script
terraform state list                 # tracked resources
terraform state show <address>       # details of one resource
```

## Repair

```bash
terraform import <address> <id>      # adopt a resource created by hand
terraform state rm <address>         # stop tracking, without destroying
terraform force-unlock <lock-id>     # lock left after an interrupted run
terraform apply -target=<address>    # emergencies only
```

## Run from another folder

```bash
terraform -chdir=terraform/environments/dev plan
```
