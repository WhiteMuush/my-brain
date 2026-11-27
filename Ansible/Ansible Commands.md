Theme: [[Ansible]]

# Ansible Commands

Everyday commands, one per need.

> [!IMPORTANT]
> Always run `ansible` from the folder that contains `ansible.cfg`.

## The essentials

```bash
ansible <group> -m <module> -a "<arguments>"
```

- **`-m`**: the module, **`-a`**: its arguments.
- Add **`-b`** to become root.

## All the commands

1. **Test the connection**:

   ```bash
   ansible all -m ansible.builtin.ping
   ```

   - `SUCCESS` and `pong` in green = SSH and Python work.

2. **See my servers**:

   ```bash
   ansible-inventory --graph
   ```

   - Shows the groups and servers of the inventory.

3. **Run a Linux command**:

   ```bash
   ansible web -m ansible.builtin.command -a "uptime"
   ```

   - **`web`**: the targeted group, `all` for all of them.
   - **`-a`**: the command to run.

4. **Install a package**:

   ```bash
   ansible web -b -m ansible.builtin.apt -a "name=tree state=present update_cache=true"
   ```

   - **`-b`**: becomes root with sudo.
   - **`state=present`**: the desired state, "must be installed".

5. **Run a playbook**:

   ```bash
   ansible-playbook site.yml --check --diff
   ansible-playbook site.yml --diff
   ```

   - **`--check`**: dry run, nothing changes.
   - **`--diff`**: shows what changes in the files.

6. **Target a single server**:

   ```bash
   ansible-playbook site.yml --limit srv01
   ```

7. **Understand an error**:

   ```bash
   ansible-playbook site.yml -vvv
   ```

   - Shows every detail, useful when the SSH connection gets stuck.

8. **Find out how to use a module**:

   - Example with the apt module: [apt module docs](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html).
   - For another module, replace `apt` in the address.
   - Go straight to the **Examples** at the bottom of the page.

> [!TIP]
> A specialized module (`apt`, `copy`, `service`) says `CHANGED` only if it really modified something.
> `command` always says `CHANGED`, because it does not know what the command does.
