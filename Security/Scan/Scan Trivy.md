Theme: [[Scan]]

# Scan Trivy

1. **Install (Debian and Ubuntu)**:

   ```bash
   sudo apt-get install -y wget gnupg
   wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
   echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
   sudo apt-get update && sudo apt-get install -y trivy
   ```

2. **Scan an image**:

   ```bash
   trivy image <image>:<tag>
   ```

3. **Scan a folder (dependencies and secrets)**:

   ```bash
   trivy fs .
   ```

4. **Scan Terraform or manifests**:

   ```bash
   trivy config terraform/
   ```

5. **Make the CI fail on serious vulnerabilities**:

   ```bash
   trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 <image>:<tag>
   ```

6. **Ignore an accepted vulnerability**: add its identifier to `.trivyignore`, with a comment line that says why.
