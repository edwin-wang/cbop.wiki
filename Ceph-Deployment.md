## Networking Infrastructure

In this reference configuration, ceph cluster will be configured with 2 network interfaces. One is for public network; anther is for private network.

![Network Figure](https://raw.githubusercontent.com/edwin-wang/cbop-image/master/ceph.png)



## Installation Guide

In this guide, the public network is 192.168.0.0/24. The private network is 172.0.0.0/24.

### Node Preparation

Refer to [Node Setup](https://github.com/edwin-wang/cbop/wiki/Node-Setup).

In Ceph deployment, this tool will install deployment tools on first node. And then the first tool will be used to deploy the whole ceph environment to other nodes.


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

   In ansible_hosts, 
   - use the IP addresses of external/public network.
   - change ssh username and password.
   - set ceph first node in cbop-ceph section. 

   For example,

   ```yaml
   [all:vars]
   ansible_ssh_user=root
   ansible_ssh_pass=PASSWORD

   [cbop:children]
   cbop-repo
   cbop-controller
   cbop-compute

   [cbop-ceph]
   ceph-mon ansible_ssh_host=192.168.1.145 ENABLE_REPO=False
   ```
   Replace `PASSWORD` with your root password. Change IP address and hostname in 'chop-repo', 'cbop-ceph' sections as well. In this example, the first node of ceph is monitor node.

4. Ensure ssh connection between deployment system and each nodes.

   ```shell
   ssh-keygen
   ssh-copy-id NODE
   ```
   Replace `NODE` to each node name including the node itself.

5. Ensure ssh connection between first node and other nodes.

   ```shell
   ssh-keygen
   ssh-copy-id OTHER_NODE
   ```
   Replace `OTHER_NODE` to each node name including the node itself.

6. Modify ansible/group_vars/cbop.yml for customization. 

   Change node information in Ceph secton.

   Make sure all hostname in ansible/group_vars/cbop.yml and ansible_hosts is same as the name in /etc/hosts on each nodes.

   Change all $var$ to the settings for your environment.

   For example,

   ```yaml
   # Variables for Ceph
   CEPH_PUBLIC: 192.168.1.0/24
   CEPH_CLUSTER: 172.30.0.0/24
   CEPH_NODES: ceph-node-0{1..3}
   CEPH_MON: ceph-node-01
   CEPH_OSD: ceph-node-01:sd{a,b} ceph-node-02:sd{a,b} ceph-node-03:sd{a,b}
   CEPH_ADMIN: ceph-node-0{1..3}
   CEPH_MDS: ceph-node-01
   CEPH_RGW: ceph-node-01
   ```

7. Deploy Ceph cluster.

   ```shell
   cd cbop/ansible
   ansible-playbook -i ansible_hosts cbop-ceph.yml
   ```

8. Wait until deployment finishes.


