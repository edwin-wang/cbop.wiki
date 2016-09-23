1. Install OS (Ubuntu Server LTS).

2. Update system and install python.

   ```shell
   sudo apt update
   sudo apt upgrade -y
   ```

   Note: For Ubuntu 14.04, you have to install ansible from Ansible PPA. Refer to - http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu.   

3. Reboot system.

4. Set password for root to enable root account.

   ```shell
   sudo passwd root
   ```

5. Install openssh-server.

   ```shell
   sudo apt install openssh-server -y
   ```

6. Enable ssh login for root by edit /etc/ssh/sshd_config. Change `PermitRootLogin` to `Yes`.

   ```shell
   PermitRootLogin yes
   ```

7. Restart ssh service

   ```shell
   sudo service ssh restart
   ```

8. Install python 2.7.

   ```shell
   sudo apt install python -y
   ```

9. Set network interface name manually.

   External/public network interface: `en0`

   Internal/private network interface: `eth0`

   Map network interface with defined name by edit /etc/udev/rules.d/70-network.rules.

   ```shell
   # external/public network interface
   SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="MAC ADDRESS", NAME="en0"
   # internal/private network interface
   SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="MAC ADDRESS", NAME="eth0"
   ```

   Replace `MAC ADDRESS` with network interface MAC address.

10. Set IP address for en0 and eth0 by editing /etc/network/interfaces.

   ```
   auto en0
   iface en0 inet static
   address 192.168.1.101
   netmask 255.255.255.0
   gateway 192.168.1.1
   dns-nameserver 192.168.1.1
   
   auto eth0
   iface eth0 inet static
   address 172.0.0.11
   netmask 255.255.255.0
   ```

11. Set host name in /etc/hostname and write all node entities in /etc/hosts.

   After set host name in /etc/hostname, run

   ```shell
   sudo hostname -F /etc/hostname
   ```

   Set node entities in /etc/hosts with IP addresses for internal/private network, for example

   ```
   # OpenPOWER OpenStack cluster
   172.0.0.11      op-controller      controller
   172.0.0.21      op-compute-01
   172.0.0.22      op-compute-02

   # Ceph cluster
   172.0.10.11      ceph-mon-01
   172.0.10.12      ceph-mon-02
   172.0.10.13      ceph-mon-03
   172.0.10.21      ceph-osd-01
   172.0.10.22      ceph-osd-02
   172.0.10.23      ceph-osd-03
   172.0.10.31      ceph-mds-01
   172.0.10.41      ceph-rgw-01
   ```

   Notice that leave the `controller` at the end of the controller line.

12. Reboot system.