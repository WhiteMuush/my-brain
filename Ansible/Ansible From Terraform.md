Theme: [[Ansible]]

# Ansible From Terraform

The split of roles: **Terraform creates** the machine (VM, network, IP), **Ansible configures it** (packages, services, files).
The link between the two is the IP address: Terraform provides it, Ansible uses it.

## The essentials

- **Terraform creates** the VM, **Ansible configures it**.
- The link between the two is **the IP**, which Terraform provides with:

```bash
terraform output -raw public_ip
```

- This IP goes into the inventory's **`ansible_host`**.

## Going further

1. **Terraform creates the VM with an `ansible` account and your public SSH key.**
   This account is only for Ansible, with sudo.
   Your personal account stays separate.

2. **Terraform exposes what Ansible needs**:

   ```hcl
   output "public_ip" {
     value = <ip resource>.address
   }

   output "admin_username" {
     value = "ansible"
   }
   ```

   - An `output` is a value Terraform shows after the apply, and that you can read again later with `terraform output`.

3. **Option A, the simplest**: the inventory reads the IP from an environment variable.

   ```yaml
   servers:
     hosts:
       vm-01:
         ansible_host: "{{ lookup('ansible.builtin.env', 'TARGET_IP') }}"
   ```

   - Nothing is hard-coded: if Terraform recreates the VM with a new IP, there is nothing to change.

   ```bash
   TARGET_IP="$(terraform -chdir=terraform/environments/dev output -raw public_ip)" \
     ansible-playbook -i ansible/inventories/dev/hosts.yml ansible/site.yml --diff
   ```

   - **`-chdir=...`**: runs Terraform in that folder without going there with `cd`.
   - **`output -raw`**: gives the raw value, without quotes, usable in a command.
   - `TARGET_IP=... ansible-playbook ...` on the same line: the variable only exists for that command.

4. **Option B**: generate an inventory file.

   ```bash
   ip="$(terraform -chdir=terraform output -raw public_ip)"
   user="$(terraform -chdir=terraform output -raw admin_username)"
   printf '[servers]\n%s ansible_user=%s\n' "$ip" "$user" > ansible/inventory.ini
   ```

   - Put `inventory.ini` in the `.gitignore`: it is regenerated every time.

5. **A recreated VM has a new SSH host key, which SSH refuses ("REMOTE HOST IDENTIFICATION HAS CHANGED").**
   For throwaway VMs, do not keep it, in `ansible.cfg`:

   ```ini
   [ssh_connection]
   ssh_args = -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null
   ```

   - **`UserKnownHostsFile=/dev/null`**: never saves the key.
     Keep this for throwaway VMs, not for long-lived servers.

6. **Wait until the VM is ready**: it is "created" for Terraform well before SSH answers.

   ```bash
   until ssh -o ConnectTimeout=5 -o BatchMode=yes ansible@"$ip" true; do sleep 5; done
   ssh ansible@"$ip" 'cloud-init status --wait'
   ```

   - **`BatchMode=yes`**: never waits for a password, fails right away if the key is not accepted.
   - **`cloud-init status --wait`**: waits for the first boot to finish.
     Otherwise `apt` is still locked and your first task fails.

7. **If SSH is closed by default**, open it for your IP only for the duration of the run, and close it again even if there is an error:

   ```bash
   (
     open_ssh_for_my_ip
     trap close_ssh EXIT
     ansible-playbook site.yml --diff
   )
   ```

   - The parentheses start a subshell: the `trap ... EXIT` runs when it ends, whether the playbook succeeds or crashes.
   - `open_ssh_for_my_ip` and `close_ssh`: your functions that add and then remove the firewall rule at your hosting provider.
