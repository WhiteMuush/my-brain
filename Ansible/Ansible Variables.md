Theme: [[Ansible]]

# Ansible Variables

## The essentials

File `inventories/lab/group_vars/web.yml`, loaded on its own for the `web` group:

```yaml
nginx_port: 8080
```

Use in a task:

```yaml
- name: Show the port
  ansible.builtin.debug:
    msg: "Port {{ nginx_port }}"
```

- **`{{ nginx_port }}`**: replaced by the value of the variable.
- **Quotes are required** when the value starts with `{{`.

## Going further

1. **Use a variable**: always `"{{ name }}"`, with the quotes when the value starts with `{{`.

   ```yaml
   - name: Create the app directory
     ansible.builtin.file:
       path: "{{ app_dir }}"
       state: directory
   ```

   Without quotes, YAML thinks it is a dictionary and crashes.

2. **Where to put a variable, from weakest to strongest (the strongest wins)**:
   1. `roles/<role>/defaults/main.yml`: a role's default value, meant to be changed.
   2. `group_vars/all.yml`: for every server.
   3. `group_vars/<group>.yml`: for one group.
   4. `host_vars/<server>.yml`: for a single server.
   5. `vars:` in the playbook.
   6. `roles/<role>/vars/main.yml`: a value internal to the role, not meant to be changed.
   7. `set_fact` and `register` during the run.
   8. `-e` on the command line: always wins.

   Simple rule: default values in the role's `defaults/`, environment-specific values in `group_vars/` or `host_vars/`.

3. **Facts, the information gathered about each server**:

   ```yaml
   - name: Show what Ansible knows
     ansible.builtin.debug:
       msg: "{{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}, IP {{ ansible_facts['default_ipv4']['address'] }}"
   ```

   - See all the facts of a server:

     ```bash
     ansible web-01 -m ansible.builtin.setup | less
     ansible web-01 -m ansible.builtin.setup -a 'filter=ansible_distribution*'
     ```

4. **Run a task only in some cases with `when`**:

   ```yaml
   - name: Install nginx on Debian and Ubuntu
     ansible.builtin.apt:
       name: nginx
     when: ansible_facts['os_family'] == "Debian"
   ```

   - No `{{ }}` in a `when`: it is already an expression.
   - Several conditions as a list = all of them must be true.

5. **Repeat a task with `loop`**:

   ```yaml
   - name: Create the users
     ansible.builtin.user:
       name: "{{ item.name }}"
       groups: "{{ item.groups }}"
       append: true
     loop:
       - { name: alice, groups: sudo }
       - { name: bob, groups: docker }
   ```

   - `item` = the current item of the list.
   - **`append: true`**: adds the groups without removing the ones the user already has.

6. **Keep the result of a task with `register`**:

   ```yaml
   - name: Read the app version
     ansible.builtin.command: /opt/app/bin/app --version
     register: app_version
     changed_when: false

   - name: Show it
     ansible.builtin.debug:
       msg: "Version: {{ app_version.stdout }}"
   ```

   - **`app_version.stdout`**: what the command printed.
     Also `.rc` (return code), `.stderr`, `.changed`.
   - **`changed_when: false`**: this command only reads, so it must never show as `changed`.

7. **The most useful filters**:
   - **`{{ port | default(8080) }}`**: value if the variable does not exist.
   - **`{{ token | mandatory }}`**: crashes right away if the variable is missing, instead of failing later.
   - `{{ name | upper }}`, `{{ name | lower }}`: uppercase, lowercase.
   - **`{{ groups['web'] | join(',') }}`**: the list of servers in the web group, separated by commas.
   - **`{{ my_list | length }}`**: the number of items.

8. **Read an environment variable from your machine (handy for secrets in CI)**:

   ```yaml
   api_token: "{{ lookup('ansible.builtin.env', 'API_TOKEN') | mandatory }}"
   ```

9. **Force a value for a single run**:

   ```bash
   ansible-playbook site.yml -e app_version=1.4.2
   ```
