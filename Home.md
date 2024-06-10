**Table of Contents**
- [Pre-Installation Steps](#pre-installation-steps)

# Pre-Installation Steps
**NOTE: WoodChuck was built and tested using a Rocky 8.9 ESXi VM with the following specifications:**
```shell
CPU: 4
MEMORY: 4096MB
HARD DISK 1: 50GB (Thin Provisioned)
CD/DVD Drive 1: Datastore ISO File (Rocky 8.9 Image)
```
1. Ensure packages are updated using `sudo yum update -y`
2. Install the latest version of Python using `dnf install python3 -y`
3. Install EPEL Package (necessary for Ansible installation, manages software packages that are not the default RHEL suported) using `sudo dnf install epel-release -y`
4. Install Ansible using `sudo dnf install ansible -y` and verify installation using `ansible --version`
5. Install pip (Python 3.11 as of this current documentation) using `sudo dnf install python3.11-pip` and then upgrade it using `pip3.11 install --upgrade pip --user`
6. Paramiko is needed to be installed when using the latest Ansible version. Install it using `pip3.11 install paramiko --user`
7. Install the Ansible Pylib using `pip install --user ansible-pylibssh`
8. Navigate to the VM's SSH directory (usually in ~/.ssh/) and run `touch config` followed by `chmod 644 config`. This is done due to OpenSSH config files needing specific permissions.
9. Edit the config file and ensure it looks like the following:
```shell
Host *
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
```
10. Make the Ansible directory using `sudo mkdir /etc/ansible` then running `sudo nano /etc/ansible/ansible.cfg` which will allow you to put the following code into that file (disables host key checking):
```shell
[defaults]
host_key_checking=False
```
#
