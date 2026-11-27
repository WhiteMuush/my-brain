Theme: [[OpenStack]]

# OpenStack Commands

```bash
# Look around
openstack image list
openstack flavor list
openstack network list
openstack server list
openstack quota show                  # what is left in the project

# Create an instance
openstack keypair create --public-key ~/.ssh/id_ed25519.pub <key>

openstack security group create web
openstack security group rule create --protocol tcp --dst-port 22 --remote-ip <your ip>/32 web
openstack security group rule create --protocol tcp --dst-port 443 web

openstack server create --flavor <flavor> --image <image> \
  --network <network> --key-name <key> --security-group web <vm>

openstack floating ip create <external network>
openstack server add floating ip <vm> <floating ip>

# Manage
openstack server stop <vm>
openstack server start <vm>
openstack server delete <vm>

# Volumes
openstack volume create --size 10 <volume>
openstack server add volume <vm> <volume>

# Debug
openstack server show <vm>
openstack console log show <vm>       # VM boot log, useful if SSH does not answer
openstack server event list <vm>
```

> [!CAUTION]
> **Never** open port 22 to `0.0.0.0/0`.
>
> Always a specific IP or range.
