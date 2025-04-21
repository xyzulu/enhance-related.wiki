## Setting up Ansible on Enhance (or any server for that matter)  

These steps help to setup Ansible using a sudo user (not root). Read more about [Ansible here](https://docs.ansible.com/ansible/latest/getting_started/introduction.html)

* Install ansible on your control server (this doesn't have to be your Enhance control server). In most cases you only need to install Ansible on one server: `apt install ansible`
* Setup a simple folder structure (perhaps in /home/user/ansible

```ansible/  
├── inventory.ini  
├── ansible.cfg  
├── playbooks/  
│      └── aptupgrade.yml  
```
* Create your inventory.ini (change to a user with sudo permission and add your server IP addresses)

```[all]  
server1 ansible_host=192.168.1.10 ansible_user=youruser  
server2 ansible_host=192.168.1.11 ansible_user=youruser  
server3 ansible_host=192.168.1.12 ansible_user=youruser 

[all:vars]  
ansible_ssh_private_key_file=~/.ssh/your_ssh_key  
ansible_become=true  
ansible_become_method=sudo
```
* Create ansible.cfg

```[defaults] 
inventory = inventory.ini  
host_key_checking = False  
retry_files_enabled = False  
```
* Generate your ssh keys
`ssh-keygen -t ed25519 -f ~/.ssh/my_custom_key`  
Copy the .pub key to the authorised_keys file of the other servers

* Test
`ansible all -a "hostname"` you will need to be in the folder where the inventory.ini is

* Create your first playbook (in the playbooks folder). This example runs sudo apt update, sudo apt upgrade and also sudo apt autoremove. Let's call this aptupgrade.yml

```---
- name: Upgrade and autoremove packages on all servers
  hosts: all
  become: yes

  tasks:
    - name: Upgrade all packages (with cache update)
      apt:
        upgrade: dist
        update_cache: yes
        cache_valid_time: 0
      register: upgrade_result

    - name: Show package upgrade output
      debug:
        var: upgrade_result.stdout_lines

    - name: Autoremove unnecessary packages
      command: apt-get autoremove -y
      register: autoremove_result

    - name: Show apt autoremove output
      debug:
        var: autoremove_result.stdout_lines


```
* Run this with `ansible-playbook playbooks/aptupgrade.yml`

* Ansible can do so much more. For example, you can run a local script on all remote objects. You can run a single command (without a playbook) across multiple servers. You can push a script to all servers and then add that to the crontab... and much more.

* Tips:   
Something like: `ansible '!server1:!server2' -a "hostname"` allows you to exclude one or more hosts
`ansible all -a "hostname" --limit server1` run on just one host  
These same ways can be applied to playbooks as well, ie `ansible-playbook playbooks/aptupgrade.yml --limit server1` or `ansible-playbook playbooks/aptupgrade.yml limit '!server1:!server2'`