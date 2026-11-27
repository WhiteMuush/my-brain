Theme: [[Linux Hardening]]

# Hardening SSH

1. **On your workstation, create a key**:

   ```bash
   ssh-keygen -t ed25519 -C "<you>@<workstation>"
   ```

2. **Copy it to the server, then test the key login**:

   ```bash
   ssh-copy-id -i ~/.ssh/id_ed25519.pub <user>@<server>
   ssh <user>@<server>
   ```

3. **Check that the server reads the `sshd_config.d` folder**:

   ```bash
   grep -i '^Include' /etc/ssh/sshd_config
   ```

4. **Create `/etc/ssh/sshd_config.d/10-hardening.conf`**:

   ```
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   AllowUsers <user>
   ```

5. **Validate the config, then restart (`ssh` on Debian and Ubuntu, `sshd` on RHEL)**:

   ```bash
   sudo sshd -t
   sudo systemctl restart ssh
   ```

6. Keep the session open and test in a **second terminal**.

7. **Check the values actually applied**:

   ```bash
   sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'
   ```

Ansible version, with validation before writing:

```yaml
- name: Harden the SSH server
  ansible.builtin.copy:
    dest: /etc/ssh/sshd_config.d/10-hardening.conf
    content: |
      PermitRootLogin no
      PasswordAuthentication no
      KbdInteractiveAuthentication no
      AllowUsers ansible
    owner: root
    group: root
    mode: "0644"
    validate: /usr/sbin/sshd -t -f %s
  notify: Restart SSH
```
