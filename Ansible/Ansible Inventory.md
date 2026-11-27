Theme: [[Ansible]]

# Ansible Inventory

The inventory is the directory of your servers.

Ansible reads from it which servers exist, how to connect to them, and which groups they belong to.

## The essentials

```yaml
all:
  vars:
    ansible_python_interpreter: /usr/bin/python3
  children:
    web:
      hosts:
        srv01:
          ansible_host: 10.0.0.5
          ansible_user: admin
```

- **`children`**: the groups.
- **`hosts`**: the servers of the group.
- **`all.vars`**: variables for every server.
- Check what Ansible understood: `ansible-inventory --graph`.

## Going further

1. **Write `inventories/dev/hosts.yml`**:

   ```yaml
   all:
     children:
       web:
         hosts:
           web-01:
             ansible_host: 10.0.1.10
           web-02:
             ansible_host: 10.0.1.11
       db:
         hosts:
           db-01:
             ansible_host: 10.0.1.20
             ansible_port: 2222
       prod_like:
         children:
           web:
           db:
   ```

   - **`all`**: the group that contains everyone, it always exists.
   - **`children`**: the subgroups.
     Here `web`, `db` and `prod_like`.
   - **`web-01`**: the server's **name** for Ansible.
     It is used in the logs and for `--limit`.
   - **`ansible_host`**: the real address (IP or DNS) used for SSH.
   - **`ansible_port`**: the SSH port, if it is not 22.
   - **`prod_like`**: a **group of groups**.
     Targeting `prod_like` is the same as targeting `web` and `db`.

2. **The same thing in INI format, shorter (both formats work)**:

   ```ini
   [web]
   web-01 ansible_host=10.0.1.10
   web-02 ansible_host=10.0.1.11

   [db]
   db-01 ansible_host=10.0.1.20 ansible_port=2222

   [prod_like:children]
   web
   db
   ```

   - A range of servers is written `web-[01:05] ...`, which gives web-01 to web-05.

3. **The most useful connection variables**:
   - **`ansible_host`**: server address.
   - **`ansible_user`**: SSH account, if different from `remote_user` in `ansible.cfg`.
   - **`ansible_port`**: SSH port.
   - **`ansible_ssh_private_key_file`**: SSH key for this server.
   - **`ansible_python_interpreter`**: Python path, if auto-detection gets it wrong.
   - **`ansible_become_password`**: sudo password.
     Put it in Vault, never in plain text.

4. **Do not put the other variables in `hosts.yml`**: store them in files next to it.

   ```
   inventories/dev/
   ├── hosts.yml
   ├── group_vars/
   │   ├── all.yml          for every server
   │   ├── web.yml          for the web group
   │   └── db.yml           for the db group
   └── host_vars/
       └── db-01.yml        for this server only
   ```

   - The file name = the name of the group or server.
     Ansible loads them on its own.
   - Example of `group_vars/web.yml`:

     ```yaml
     nginx_port: 443
     app_env: dev
     ```

5. **Check what Ansible understood**:

   ```bash
   ansible-inventory -i inventories/dev/hosts.yml --graph
   ansible-inventory -i inventories/dev/hosts.yml --host web-01
   ansible web -i inventories/dev/hosts.yml -m ansible.builtin.ping
   ```

   - **`--graph`**: the tree of groups and servers.
   - **`--host web-01`**: every variable this server will receive, once everything is merged.
     Perfect for debugging.

6. **Target only part of it**:

   ```bash
   ansible-playbook site.yml --limit web-01
   ansible-playbook site.yml --limit 'web:!web-02'
   ```

   - **`--limit web-01`**: a single server.
   - **`'web:!web-02'`**: the web group, except web-02.
     The quotes stop the shell from interpreting the `!`.
