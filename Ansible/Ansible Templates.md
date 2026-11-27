Theme: [[Ansible]]

# Ansible Templates

A template is a config file with blanks.

Ansible fills the blanks with your variables, then copies the result to the server.
The language of the blanks is called **Jinja2**, and the file ends with `.j2`.

## The essentials

The file `templates/site.conf.j2`, with one blank:

```jinja
server {
    listen {{ nginx_port }};
}
```

The task that fills it and copies it to the server:

```yaml
- name: Deploy the nginx config
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
```

- **`src`**: the `.j2` template, **`dest`**: the final file on the server.

## Going further

1. **Write `roles/nginx/templates/site.conf.j2`**:

   ```jinja
   {{ ansible_managed | comment }}

   server {
       listen {{ nginx_port }};
       server_name {{ nginx_server_name | default(inventory_hostname) }};

   {% for location in nginx_locations %}
       location {{ location.path }} {
           proxy_pass {{ location.backend }};
       }
   {% endfor %}

   {% if nginx_enable_gzip %}
       gzip on;
   {% endif %}
   }
   ```

   - **`{{ variable }}`**: replaced by the value of the variable.
   - `{% for ... %}` ... `{% endfor %}`: repeats the block for each item of the list.
   - `{% if ... %}` ... `{% endif %}`: includes the block only if the condition is true.
   - **`{# text #}`**: a Jinja comment, which does not appear in the final file.
   - **`{{ ansible_managed | comment }}`**: adds "file managed by Ansible" at the top.
     It warns colleagues that their manual edits will be overwritten.
   - **`inventory_hostname`**: the server's name in the inventory.

2. **Give the values in `roles/nginx/defaults/main.yml`**:

   ```yaml
   nginx_port: 80
   nginx_enable_gzip: true
   nginx_locations:
     - path: /
       backend: http://127.0.0.1:8080
     - path: /api
       backend: http://127.0.0.1:9000
   ```

3. **Deploy the template**:

   ```yaml
   - name: Deploy the site config
     ansible.builtin.template:
       src: site.conf.j2
       dest: /etc/nginx/sites-available/default
       owner: root
       group: root
       mode: "0644"
       backup: true
     notify: Reload nginx
   ```

   - **`src`**: in a role, Ansible looks in the role's `templates/` folder on its own.
   - **`backup: true`**: keeps a dated copy of the old file on the server, just in case.
   - **`notify`**: reloads nginx only if the file really changed.
     The handler tests the config with `nginx -t` before reloading (full example in the Ansible Playbook note).
   - **`validate: <command> %s`**: tests the file **before** putting it in place.
     Use it only for a **complete** config file, like `sshd_config` (`validate: /usr/sbin/sshd -t -f %s`).
     A piece of config, like an nginx site, would always fail the test.

4. **See the result without changing anything**:

   ```bash
   ansible-playbook site.yml --check --diff --tags config
   ```

   `--diff` shows the lines added and removed in the file.

`template` or `copy`?
- `copy`: the file is identical everywhere.
  It goes in `files/`.
- `template`: the file contains variables.
  It goes in `templates/`.
