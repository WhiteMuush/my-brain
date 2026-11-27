Theme: [[Ansible]]

# Ansible Playbook

## The essentials

```yaml
---
- name: Install and start nginx
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Make sure nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --diff
```

- **`hosts`**: the targeted group.
- **`become: true`**: becomes root.
- **`tasks`**: the list of tasks, each one = a `name` + a module.
- Run it a 2nd time: you must get `changed=0`.

## Going further

1. **A complete playbook, with what is used most often**:

   ```yaml
   ---
   - name: Configure the web servers
     hosts: web
     become: true
     gather_facts: true
     vars:
       app_port: 8080

     tasks:
       - name: Install the packages
         ansible.builtin.apt:
           name: [nginx, curl]
           state: present
           update_cache: true
           cache_valid_time: 3600
         tags: [packages]

       - name: Deploy the nginx config
         ansible.builtin.template:
           src: templates/site.conf.j2
           dest: /etc/nginx/sites-available/default
           owner: root
           group: root
           mode: "0644"
         notify: Reload nginx
         tags: [config]

       - name: Make sure nginx is running
         ansible.builtin.service:
           name: nginx
           state: started
           enabled: true

     handlers:
       - name: Check the nginx config
         ansible.builtin.command: nginx -t
         changed_when: false
         listen: Reload nginx

       - name: Reload the nginx service
         ansible.builtin.service:
           name: nginx
           state: reloaded
         listen: Reload nginx
   ```

2. **What each line does**:

   **Play header**
   - **`name`**: a sentence that says what the play does.
     It is shown during the run.
   - **`hosts: web`**: the targeted inventory group.
   - **`become: true`**: becomes root with sudo.
     You can also set it only on the tasks that need it.
   - **`gather_facts: true`**: gathers the server information at the start (OS, IP...).
     Enabled by default.
   - **`vars`**: variables for this play.

   **Tasks**
   - A task = a `name` + a module.
     Always write the full module name (`ansible.builtin.apt`, not `apt`).
   - **`name: [nginx, curl]`**: giving a list to the `apt` module installs everything at once, faster than a loop.
   - `update_cache: true` + `cache_valid_time: 3600`: runs an `apt update`, unless the last one is less than an hour old.
   - **`mode: "0644"`**: **always in quotes**.
     Without quotes, YAML reads a number and the permissions end up wrong.
   - **`tags`**: a label to run only some tasks with `--tags config`.

   **Handlers**
   - **`notify: Reload nginx`**: "if this task changed something, notify the Reload nginx handler".
   - The handler runs **only once, at the end of the play**, even if 5 tasks notified it.
   - If nothing changed, it does not run.
     No needless restart.
   - **`listen: Reload nginx`**: both handlers listen to the same name.
     They run in the order they are written.
   - Result: `nginx -t` tests the config first.
     If it is wrong, Ansible stops **before** reloading, and the running nginx keeps working.
   - The name in `notify` must be **exactly** the one in `listen` (or a handler's `name`).

3. **Run**:

   ```bash
   ansible-playbook site.yml --syntax-check     # YAML or structure errors
   ansible-playbook site.yml --check --diff     # dry run
   ansible-playbook site.yml --diff             # for real
   ```

   In a dry run, `command` and `shell` tasks do not run: Ansible cannot guess their effect.

4. **Read the result**:
   - `ok` (green): nothing to do, it was already fine.
   - `changed` (yellow): Ansible modified something.
   - `skipping` (blue): task skipped, its `when` condition was false.
   - `failed` (red): error.
     Ansible stops on that server, the others carry on.
   - **`unreachable`**: SSH impossible.
   - The `PLAY RECAP` at the end sums everything up per server.
     You need `failed=0` and `unreachable=0`.

5. **Check idempotence**: run it a 2nd time.
   You need `changed=0` everywhere.
   A task that is always `changed` is badly written (often a `command` without `creates` or `changed_when`).

6. **Update a group of servers little by little**:

   ```yaml
   - name: Update the web servers
     hosts: web
     serial: 1
     max_fail_percentage: 0
   ```

   - **`serial: 1`**: one server at a time.
     The others keep answering in the meantime.
   - **`max_fail_percentage: 0`**: at the first failure, it stops before breaking the next ones.
