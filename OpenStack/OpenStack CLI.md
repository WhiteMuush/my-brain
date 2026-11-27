Theme: [[OpenStack]]

# OpenStack CLI

1. **Install the client**:

   ```bash
   sudo apt-get install -y pipx
   pipx install python-openstackclient
   pipx ensurepath
   ```

2. **Write `~/.config/openstack/clouds.yaml` (the password is in plain text there, never in Git)**:

   ```yaml
   clouds:
     <cloud>:
       auth:
         auth_url: https://<keystone>/v3
         username: <user>
         password: <password>
         project_name: <project>
         user_domain_name: Default
         project_domain_name: Default
       region_name: <region>
       interface: public
       identity_api_version: 3
   ```

   The provider often gives this file ready to use in Horizon: **API Access > Download clouds.yaml**.

3. **Protect the file**:

   ```bash
   chmod 600 ~/.config/openstack/clouds.yaml
   ```

4. **Pick the cloud and test**:

   ```bash
   export OS_CLOUD=<cloud>
   openstack token issue
   ```

5. **Never mix `OS_CLOUD` with the `OS_*` variables of an `openrc` file**:

   ```bash
   env | grep '^OS_'
   ```

Error 401: the server answered, the credentials are wrong.
