Theme: [[Scan]]

# Scan ansible-lint

1. **Install**:

   ```bash
   pipx install ansible-lint
   ```

2. **Create `.ansible-lint` at the root of the Ansible folder**:

   ```yaml
   profile: production
   exclude_paths:
     - .cache/
   ```

3. **Run**:

   ```bash
   ansible-playbook site.yml --syntax-check
   ansible-lint
   ```

4. **Fix automatically what can be fixed**:

   ```bash
   ansible-lint --fix
   ```

5. **Ignore a rule on a single line**:

   ```yaml
   - name: Read the version
     ansible.builtin.command: app --version  # noqa: no-changed-when
   ```
