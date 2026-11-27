Theme: [[OpenStack]]

# OpenStack DevStack

All of OpenStack on a single VM, for learning.

Never in production.

1. Prepare a throwaway VM: Ubuntu LTS, 12 GB of RAM, 6 cores, 80 GB of disk, **static IP**.
   Take a snapshot before the installation.

2. **Check virtualization**:

   ```bash
   grep -cE '(vmx|svm)' /proc/cpuinfo      # 0 = no KVM, add LIBVIRT_TYPE=qemu
   ```

3. **Create the `stack` user (DevStack refuses root)**:

   ```bash
   sudo apt-get install -y git acl
   sudo useradd -s /bin/bash -d /opt/stack -m stack
   sudo chmod +x /opt/stack
   echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
   sudo -u stack -i
   ```

4. **Get DevStack on the latest stable branch**:

   ```bash
   git clone https://opendev.org/openstack/devstack
   cd devstack
   git branch -r | grep stable | tail -3
   git checkout stable/<version>
   ```

5. **Write `local.conf`**:

   ```ini
   [[local|localrc]]
   ADMIN_PASSWORD=<password>
   DATABASE_PASSWORD=$ADMIN_PASSWORD
   RABBIT_PASSWORD=$ADMIN_PASSWORD
   SERVICE_PASSWORD=$ADMIN_PASSWORD

   HOST_IP=<private ip of the VM>
   FLOATING_RANGE=172.24.4.0/24

   disable_service tempest
   disable_service swift

   LOGFILE=/opt/stack/logs/stack.sh.log
   LOGDAYS=2
   ```

6. **If the VM has less than 16 GB, add swap (otherwise `stack.sh` gets killed halfway)**:

   ```bash
   sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile
   sudo mkswap /swapfile && sudo swapon /swapfile
   ```

7. **Run (30 to 60 minutes)**:

   ```bash
   ./stack.sh
   ```

8. **If it fails**:

   ```bash
   tail -50 /opt/stack/logs/stack.sh.log
   ./unstack.sh && ./clean.sh && ./stack.sh
   ```

9. **Horizon without exposing it to the internet**:

   ```bash
   ssh -L 8080:localhost:80 <user>@<vm>
   ```

   Then http://localhost:8080/dashboard

DevStack does not survive a reboot: run `./stack.sh` again or go back to the snapshot.
