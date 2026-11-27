Theme: [[Scan]]

# Scan Checkov

1. **Install**:

   ```bash
   pipx install checkov
   ```

2. **Scan the Terraform code**:

   ```bash
   checkov -d terraform/ --framework terraform --compact
   ```

3. **Scan the plan, more accurate because values are resolved**:

   ```bash
   terraform plan -out=tfplan.bin
   terraform show -json tfplan.bin > tfplan.json
   checkov -f tfplan.json
   ```

4. **Ignore a rule on one resource, with the reason**:

   ```hcl
   resource "<type>" "<name>" {
     # checkov:skip=<RULE_ID>: <reason>
   }
   ```

5. **In CI, output readable by GitLab**:

   ```bash
   checkov -d terraform/ -o junitxml > checkov.xml
   ```

   `--soft-fail` to report without blocking while it is being rolled out.
