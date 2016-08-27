# Wiki of Cloud Builder for OpenPOWER-based System

This project is to deploy cloud environment for OpenPOWER-based system with OpenStack and Ceph. It also provides a reference cloud configuration for OpenPOWER.

![OpenPOWER Ready](https://raw.githubusercontent.com/edwin-wang/cbop-image/master/op_ready.png)

## System Planning

### Supported OpenPOWER System

Most scripts in repository are written in YAML for ansible. The original intention is for all OpenPOWER systems.

At present, this configuration has been verified on Zoom RedPOWER C210, Tyan TN71-BP012, IBM MTM8348, IBM MTM8335.

### Operation System

This project is intended to support both Ubuntu and CentOS. At current stage, it only supports Ubuntu as the RDO for RHEL/CentOS is not ready.

For Ubuntu, LTS version is recommeded for its deployment.

Support list for Ubuntu,

- Ubuntu 14.04 LTS
- Ubuntu 16.04 LTS



Support list for CentOS,

- TBD



### OpenStack

In this configuration, the core services will be included as follows. The dashboard service, horizon, is in the scope as well.

* Keystone
* Glance
* Nova
* Neutron
* Cinder
* Swift [TBD]

Support list for OpenStack,

- Mitaka

### Ceph

Major Ceph common packages are all supported within Ubuntu. This configuration will deploy Ceph cluster with ceph-deploy tool.

* ceph-mon
* ceph-osd
* ceph-mds
* ceph-admin
* ceph-rgw

Support list for Ubuntu,

- Jewel

## Demo
OpenStack
- YouTube: https://youtu.be/atXMB3q58KQ
- Youku: http://v.youku.com/v_show/id_XMTY4NzM4OTU2OA==.html