Theme: [[Ansible]]

# Ansible Basics

## The essentials

- **Ansible** connects to your servers over **SSH** and configures them for you.
- The servers only need **SSH and Python**, no agent.
- You describe the **desired state** ("tree installed"), not the commands to type.
- Running it again gives the same result: that is **idempotence**.
- **Green `ok`** = it was already fine, **yellow `changed`** = Ansible modified something.

## Going further

1. **The vocabulary, to know before anything else**:
   - **Control node**: your machine, the one that runs Ansible.
     Linux or WSL, not Windows directly.
   - **Managed host**: a server that Ansible configures.
   - **Inventory**: the list of your servers, sorted into groups (`web`, `db`...).
   - **Module**: a ready-made action.
     `apt` installs a package, `copy` copies a file, `service` starts a service.
     There are thousands of them.
   - **Task**: a call to a module, with a name that says what it does.
   - **Playbook**: a YAML file that says "on this group of servers, do these tasks".
   - **Role**: a reusable bundle of tasks, stored in a folder (e.g. an `nginx` role).
   - **Handler**: a task that only runs when it is notified.
     Typically: restart a service after changing its config.
   - **Facts**: the information Ansible gathers about each server at the start (OS, IP, RAM...).

2. The most important idea: **idempotence**.
   Running the same playbook 10 times gives the same result as running it once.
   If nginx is already installed, Ansible does nothing and shows it in green (`ok`).
   That is why you describe a **desired state** and not a sequence of commands.

3. **Install Ansible on your machine**:

   ```bash
   sudo apt-get install -y pipx
   pipx install --include-deps ansible
   pipx inject ansible ansible-lint
   pipx ensurepath
   ansible --version
   ```

   - `pipx` installs Ansible in its own corner, without breaking the system Python.
   - `--include-deps` also installs the `ansible-playbook`, `ansible-galaxy`, etc. commands.
   - `ansible --version` must show the version and the path of the config in use.

Next step: the Ansible Inventory note.
