Theme: [[Secrets]]

# Secrets Ansible Vault

1. **Create the password file, outside the repository**:

   ```bash
   echo '<password>' > ~/.vault_pass
   chmod 600 ~/.vault_pass
   ```

2. **Create the encrypted file**:

   ```bash
   ansible-vault create inventories/dev/group_vars/all/vault.yml --vault-password-file ~/.vault_pass
   ```

   Content, each secret prefixed with `vault_`:

   ```yaml
   vault_db_password: "<secret>"
   ```

3. **Reference it in plain text in `inventories/dev/group_vars/all/vars.yml`**:

   ```yaml
   db_password: "{{ vault_db_password }}"
   ```

4. **Add `no_log: true` on every task that handles the secret.**

5. **Run the playbook**:

   ```bash
   ansible-playbook site.yml --vault-password-file ~/.vault_pass
   ansible-playbook site.yml --ask-vault-pass
   ```

6. **Everyday commands**:

   ```bash
   ansible-vault view vault.yml
   ansible-vault edit vault.yml
   ansible-vault encrypt file.yml
   ansible-vault rekey vault.yml                          # change the password
   ansible-vault encrypt_string '<secret>' --name 'db_password'   # a single value
   ```

Without Vault, read the secret from the environment:

```yaml
db_password: "{{ lookup('ansible.builtin.env', 'DB_PASSWORD') | mandatory }}"
```
