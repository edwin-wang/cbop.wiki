
### Networking Infrastructure

The networking in this deployment is based on LinuxBridge but OVS is also supported. For the tenant isolation, Vxlan is used by default. All parameters can be modified in neutron and nova configurations.

In this reference configuration, each node has to be configurated with 2 network interfaces. One is for public network; anther is for private network.

![Network Figure](https://raw.githubusercontent.com/edwin-wang/cbop-image/master/network.png)



## Installation Guide

In this guide, the external/public network is 192.168.0.0/24. The internal/private network is 172.0.0.0/24.

### Controller/Compute Node

Refer to [Node Setup](https://github.com/edwin-wang/cbop/wiki/Node-Setup).


### Deployment System

1. Install ansible and git.

   ```shell
   sudo apt install ansible git -y
   ```

2. Clone the repository.

   ```shell
   git clone https://github.com/edwin-wang/cbop
   ```

3. Modify cbop/ansible/ansible_hosts and set root password.

   In ansible_hosts, use the IP addresses of external/public network.

   For example,

   ```yaml
   [all:vars]
   ansible_ssh_user=root
   ansible_ssh_pass=PASSWORD

   [cbop:children]
   cbop-repo
   cbop-controller
   cbop-compute

   [cbop-repo]
   op-controller ansible_ssh_host=192.168.1.101

   [cbop-controller]
   op-controller ansible_ssh_host=192.168.1.101 ENABLE_REPO=False

   [cbop-compute]
   op-compute-01 ansible_ssh_host=192.168.1.102 ENABLE_REPO=False
   op-compute-02 ansible_ssh_host=192.168.1.102 ENABLE_REPO=False
   ```
   Replace `PASSWORD` with your root password. Change IP address and hostname in 'chop-repo', 'cbop-controller' and 'cbop-compute' sections as well.

4. Ensure ssh connection between deployment system and each nodes.

   ```shell
   ssh-keygen
   ssh-copy-id NODE
   ```
   Replace `NODE` to each node name.

   Or set environment varible `ANSIBLE_HOST_KEY_CHECKING=False`.

5. Modify ansible/group_vars/cbop.yml for customizaton. 

   Change `NOVNCPROXY_BASE_URL_IP` to external/public IP address of controller node.

6. Modify variables for deployment by editing group_vars/cbop.yml.

7. Deploy controller node.

   ```shell
   cd cbop/ansible
   ansible-playbook -i ansible_hosts cbop-controller.yml
   ```

8. Deploy compute node.

   ```shell
   ansible-playbook -i ansible_hosts cbop-compute.yml
   ```

   Controller node and compute node can be deployed parallelly.

9. Wait untill deployment finishes. The dashboard is on the controller node. It can be access via browse.

   > http://***CONTROLLER***/horizon

   Replace `CONTROLLER` with your controller external IP.
   Default username: `admin`
   Default password: `nova`





## Q&A

1. Can these scripts be run on x86 system?

   By default, all scripts are designed for OpenPOWER-based systems. You need to modify some parts of the scripts if you want to run it on x86 system. It is not in maintenance scope.

2. Can it be deployed in nested KVM on OpenPOWER system?

   Yes. The scripts are able to deploy on virtual machine. In compute node, kvm_pr will be loaded. The performance is not as good as kvm_hv.

3. How to create public and private after provisioning?

   ```shell
   # Create public network
   neutron net-create public --router:external True --provider:physical_network public --provider:network_type flat

   # Create private network
   neutron net-create private --router:external False --provider:network_type vxlan
   ```