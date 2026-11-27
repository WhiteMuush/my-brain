Theme: [[Ansible]]

# Ansible Roles

A role is a folder that holds everything needed to install one thing (nginx, docker, a user...).
You write it once, then call it from any playbook.

## The essentials

```
roles/nginx/
├── tasks/main.yml       the tasks
├── handlers/main.yml    the restarts
├── templates/           the .j2 files
└── defaults/main.yml    the default variables
```

Call in `site.yml`:

```yaml
- name: Configure the web servers
  hosts: web
  become: true
  roles:
    - nginx
```

- A role = **one folder per thing to install**, reusable everywhere.

## Going further

1. **Create the role**:

   ```bash
   ansible-galaxy role init roles/<name>
   ```

   This creates these folders:

   ```
   roles/<name>/
   ├── defaults/main.yml    default values, meant to be changed
   ├── vars/main.yml        internal values, not meant to be changed
   ├── tasks/main.yml       the tasks, the core of the role
   ├── handlers/main.yml    the handlers (restart a service...)
   ├── templates/           .j2 files with variables
   ├── files/               files copied as they are
   ├── meta/main.yml        description and dependencies of the role
   └── tests/               delete it if you do not use it
   ```

   - `defaults` versus `vars`: `defaults` has the **lowest** priority, so any `group_vars` can change it.
     `vars` has a **high** priority, keep it for what must not move.
   - Delete the empty folders: less noise.

2. Put the variables in `defaults/main.yml`, **prefixed with the role name**:

   ```yaml
   ---
   # User that runs the app
   app_user: app
   # Installation folder
   app_dir: /opt/app
   # Version to install, change it together with its sha256 sum
   app_version: "1.2.3"
   app_sha256: <sha256 sum of the archive>
   ```

   - The `app_` prefix stops a variable from another role with the same name from overwriting yours.
   - A comment line above each variable: that is the role's documentation.

3. **Write `tasks/main.yml`**:

   ```yaml
   ---
   - name: Create the app user
     ansible.builtin.user:
       name: "{{ app_user }}"
       system: true
       shell: /usr/sbin/nologin
       create_home: false

   - name: Create the app directory
     ansible.builtin.file:
       path: "{{ app_dir }}"
       state: directory
       owner: "{{ app_user }}"
       group: "{{ app_user }}"
       mode: "0750"

   - name: Download the archive
     ansible.builtin.get_url:
       url: "https://example.org/app-{{ app_version }}.tar.gz"
       dest: "{{ app_dir }}/app-{{ app_version }}.tar.gz"
       checksum: "sha256:{{ app_sha256 }}"
       mode: "0644"

   - name: Deploy the config
     ansible.builtin.template:
       src: app.conf.j2
       dest: /etc/app/app.conf
       owner: root
       group: "{{ app_user }}"
       mode: "0640"
     notify: Restart app
   ```

   - `system: true` + `shell: /usr/sbin/nologin`: a service account.
     Nobody can log in with it.
   - **`mode: "0750"`**: the owner does everything, its group reads, the others nothing.
   - `dest` with the **full file name** in `get_url`: with just a folder, Ansible downloads it again every time.
   - **`checksum`**: checks that the archive is the right one.
     If someone modified it, the task fails.
   - `mode: "0640"` on the config: readable by the app, invisible to other accounts (useful if there is a password in it).

4. **Write `handlers/main.yml`**:

   ```yaml
   ---
   - name: Restart app
     ansible.builtin.service:
       name: app
       state: restarted
   ```

5. **If `tasks/main.yml` gets long, split it into pieces**:

   ```yaml
   ---
   - name: Install
     ansible.builtin.import_tasks: install.yml

   - name: Configure
     ansible.builtin.import_tasks: configure.yml
   ```

6. **The rules for an idempotent role**:
   - Always prefer a real module (`apt`, `file`, `service`...) over `command` or `shell`.
   - If `command` is required, add `creates: <file>`: the command does not run again if the file already exists.
   - A command that only reads: `changed_when: false`.
   - A complete config file: `validate: <test command> %s`.
   - **Never** `ignore_errors: true` to get past an error: it hides the real problems.

7. **A secret is never written in plain text in the role**:

   ```yaml
   app_token: "{{ lookup('ansible.builtin.env', 'APP_TOKEN') | mandatory }}"
   ```

   And `no_log: true` on the task that uses it, so it does not appear in the logs.
   See also the Secrets Ansible Vault note.

8. **Call the role in `site.yml`, then test**:

   ```yaml
   - name: Install the app
     hosts: app
     become: true
     roles:
       - <name>
   ```

   ```bash
   ansible-playbook site.yml --check --diff
   ansible-playbook site.yml --diff
   ansible-playbook site.yml --diff     # 2nd run: changed=0 expected
   ```

9. **Check the quality**:

   ```bash
   ansible-lint roles/<name>
   ```
