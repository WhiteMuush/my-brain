Theme: [[Linux Hardening]]

# Hardening Firewall

1. **Install ufw**:

   ```bash
   sudo apt install ufw
   ```

2. **Set the default rules**:

   ```bash
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   ```

3. Allow SSH **before** enabling, otherwise the session is cut:

   ```bash
   sudo ufw limit OpenSSH
   ```

   Or only from one IP:

   ```bash
   sudo ufw allow from <ip> to any port 22 proto tcp
   ```

4. **Open the other useful ports**:

   ```bash
   sudo ufw allow 443/tcp
   ```

5. **Enable and check**:

   ```bash
   sudo ufw enable
   sudo ufw status numbered
   ```

6. **Delete a rule by its number**:

   ```bash
   sudo ufw delete <number>
   ```

Ansible version (`community.general` collection), in this order:

```yaml
- name: Allow SSH before enabling the firewall
  community.general.ufw:
    rule: limit
    name: OpenSSH

- name: Deny incoming traffic by default
  community.general.ufw:
    direction: incoming
    policy: deny

- name: Enable the firewall
  community.general.ufw:
    state: enabled
```
