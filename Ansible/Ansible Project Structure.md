Theme: [[Ansible]]

# Ansible Project Structure

## The essentials

```
ansible-lab/
├── ansible.cfg
├── site.yml
├── inventories/
│   └── lab/
│       ├── hosts.yml
│       └── group_vars/
└── roles/
```

```ini
[defaults]
inventory = inventories/lab/hosts.yml
```

- Always run `ansible` from the folder that contains **`ansible.cfg`**.
- One folder under `inventories/` = **one environment** (lab, staging, prod).

## Going further

1. **Create the tree**:

   ```
   ansible/
   ├── ansible.cfg              Ansible settings for this project
   ├── site.yml                 the main playbook
   ├── requirements.yml         the collections to install
   ├── inventories/
   │   ├── dev/
   │   │   ├── hosts.yml        the dev servers
   │   │   ├── group_vars/      variables per group
   │   │   └── host_vars/       variables per server
   │   └── prod/
   │       └── ...              same for prod
   └── roles/
       └── common/              a role (see the Ansible Roles note)
   ```

   - One inventory folder **per environment**: you switch targets just with `-i inventories/prod/hosts.yml`.
   - The code (roles, playbooks) is the same everywhere.
     Only the variables change between dev and prod.

2. **Write `ansible.cfg`**:

   ```ini
   [defaults]
   inventory = inventories/dev/hosts.yml
   remote_user = ansible
   forks = 10
   callbacks_enabled = ansible.posix.profile_tasks

   [ssh_connection]
   ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=accept-new
   pipelining = True
   ```

   - **`inventory`**: the inventory used if you do not pass `-i`.
     Set the dev one, so you never touch prod by accident.
   - **`remote_user`**: the SSH account used on the servers.
     A dedicated `ansible` account is cleaner than your personal account.
   - **No `private_key_file`**: the config is shared, everyone keeps their key at home (`~/.ssh/id_ed25519` or `~/.ssh/config`).
   - **No `interpreter_python`**: the Python path is set in the inventory, with `ansible_python_interpreter` in `all.vars`.
   - **`forks = 10`**: number of servers handled at the same time. 5 by default.
   - **`callbacks_enabled = ansible.posix.profile_tasks`**: shows the time of each task, handy to find the slow ones.
     Needs the `ansible.posix` collection.
   - `ControlMaster` + `ControlPersist=60s`: keeps the SSH connection open for 60 s and reuses it.
     Much faster.
   - **`StrictHostKeyChecking=accept-new`**: accepts the key of a server never seen before, but refuses if the key of a known server changes.
     This is the protection against spoofing.
   - **`pipelining = True`**: fewer SSH round trips per task.
     Faster.

3. **WSL trap**: Ansible **ignores** `ansible.cfg` if the folder is world-writable, which is the case under `/mnt/c/...`.
   - Message: `Ansible is being run in a world writable directory ... ignoring it as an ansible.cfg source`.
   - Fix: keep the project in your Linux home (`~/projects/...`), or force the file:

     ```bash
     export ANSIBLE_CONFIG="$PWD/ansible.cfg"
     ```

4. **Write `requirements.yml`**:

   ```yaml
   collections:
     - name: ansible.posix
       version: ">=2.0.0,<3.0.0"
     - name: community.general
   ```

   - A **collection** = a bundle of extra modules.
     For example `ansible.posix` brings `authorized_key`, `community.general` brings `ufw`.
   - **`version: ">=2.0.0,<3.0.0"`**: accepts v2 updates, but not a v3 that could break everything.

5. **Install the collections**:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

6. **Write `site.yml`, which calls the roles**:

   ```yaml
   ---
   - name: Configure every server
     hosts: all
     become: true
     roles:
       - common

   - name: Configure the web servers
     hosts: web
     become: true
     roles:
       - nginx
   ```

   - A playbook can contain **several "plays"**: each one targets a different group.
   - Here, `common` runs on every server, then `nginx` only on the `web` group.

7. **Check that everything is read correctly**:

   ```bash
   ansible --version              # the "config file" line must show your ansible.cfg
   ansible-inventory --graph      # your groups and servers
   ansible all -m ansible.builtin.ping
   ```
