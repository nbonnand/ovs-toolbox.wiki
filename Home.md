![header](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/header.jpg)

# ovs-toolbox wiki

![header](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/header2.jpg)

### ovs-toolbox.py is a graphical user interface for local or remote Open vSwitch administration.

## O) ovs-toolbox overview
### [0.1) IHM main menu](https://github.com/nbonnand/ovs-toolbox/wiki/IHM-main_menu)
## 1) ovs-toolbox communication profiles
### [1.1) Purpose of communication profiles](https://github.com/nbonnand/ovs-toolbox/wiki/Communication-profiles)
### [1.2) ssh host access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/ssh-access-profile-example)
### [1.3) sudo access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/sudo-access-profile-example)
### [1.4) paramiko with login/password access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/communication-profile-with-paramiko-and-password)
### [1.5) AWS EC2 Ubuntu access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/AWS-EC2-ubuntu-access-profile-example)
### [1.6) AWS EC2 RedHat access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/AWS-EC2-redhat-access-profile)
### [1.7) Proxying commands through a custom script](https://github.com/nbonnand/ovs-toolbox/wiki/Proxying-commands-through-a-custom-script)
## 2) Open vSwitch basic admin
### [2.1.1) Creating a new bridge](https://github.com/nbonnand/ovs-toolbox/wiki/creating-a-new-bridge)
### [2.1.2) Selecting an existing bridge](https://github.com/nbonnand/ovs-toolbox/wiki/Select-an-existing-bridge)

### [2.2) Adding a port](https://github.com/nbonnand/ovs-toolbox/wiki/adding-a-port)
### [2.3) Changing port vlan](https://github.com/nbonnand/ovs-toolbox/wiki/changing-port-vlan)
### [2.4) Changing port trunk settings](https://github.com/nbonnand/ovs-toolbox/wiki/changing-port-trunk-settings)
### [2.5) Changing interface type](https://github.com/nbonnand/ovs-toolbox/wiki/Changing-interface-type)
### [2.6) Deleting a port](https://github.com/nbonnand/ovs-toolbox/wiki/Deleting-a-port)
### [2.7) Displaying interface status and stats](https://github.com/nbonnand/ovs-toolbox/wiki/Displaying-interface-status)
### [2.7) Disabling/Enabling a port](https://github.com/nbonnand/ovs-toolbox/wiki/Disabling-port)
## 3) Graphing Flows
### [3.1) With NetFlow and NTOP](https://github.com/nbonnand/ovs-toolbox/wiki/NetFlow)
### [3.2) With sFlow and NTOP](https://github.com/nbonnand/ovs-toolbox/wiki/sFlow)
### [3.3) With IPFIX](https://github.com/nbonnand/ovs-toolbox/wiki/IPFIX)

## 4) Plotnetcfg
### [4.1) Using Plotnetcfg to display network graph](https://github.com/nbonnand/ovs-toolbox/wiki/Plotnetcfg)

## 5) Mirroring
### [5.1) Creation of a dummy interface](https://github.com/nbonnand/ovs-toolbox/wiki/Dummy-interface-creation)
### [5.2) Port mirroring](https://github.com/nbonnand/ovs-toolbox/wiki/port-mirroring)
### [5.3) Vlan mirroring](https://github.com/nbonnand/ovs-toolbox/wiki/vlan-mirroring)

## 6) Ingress policing
### [6.1) Ingress policing configuration](https://github.com/nbonnand/ovs-toolbox/wiki/ingress-policing)
### [6.2) Removing Ingress policing configuration](https://github.com/nbonnand/ovs-toolbox/wiki/removing-ingress-policing)

## 7) QOS
### [7.0) Reference example](https://github.com/nbonnand/ovs-toolbox/wiki/qos-reference-example)
### [7.1) Queues configuration](https://github.com/nbonnand/ovs-toolbox/wiki/queue)
### [7.2) QOS configuration](https://github.com/nbonnand/ovs-toolbox/wiki/qos)
### [7.3) Mapping QOS with Queues](https://github.com/nbonnand/ovs-toolbox/wiki/Mapping-QOS-with-queues)
### [7.4) Associating network traffic with QOS mapid](https://github.com/nbonnand/ovs-toolbox/wiki/Associating-network-traffic-and-QOS-mapid)
### [7.5) Applying QOS to egress port](https://github.com/nbonnand/ovs-toolbox/wiki/Applying-QOS-to-egress-port)
### [7.6) Testing QOS - iperf](https://github.com/nbonnand/ovs-toolbox/wiki/Testing-QOS---iperf)
### [7.7) Unlinking a queue from QOS](https://github.com/nbonnand/ovs-toolbox/wiki/Unlinking-queue-from-QOS)
### [7.8) Removing QOS from an egress port](https://github.com/nbonnand/ovs-toolbox/wiki/Removing-QOS-from-an-egress-port)
### [7.9) Deleting QOS from QOS db](https://github.com/nbonnand/ovs-toolbox/wiki/Deleting-QOS-from-QOS-db)
### [7.10) Deleting Queue from Queue db](https://github.com/nbonnand/ovs-toolbox/wiki/Deleting-Queue-from-Queue-db)


## 8) Bonding interfaces
### [8.0) Example](https://github.com/nbonnand/ovs-toolbox/wiki/bond-example)
### [8.1) veth pairs creation](https://github.com/nbonnand/ovs-toolbox/wiki/veth-pairs-creation)
### [8.2) Bond creation](https://github.com/nbonnand/ovs-toolbox/wiki/bond-creation)
### [8.3) Verification](https://github.com/nbonnand/ovs-toolbox/wiki/bond-verification)
### [8.4) Bond testing](https://github.com/nbonnand/ovs-toolbox/wiki/Bond-testing)
### [8.5) Bond status](https://github.com/nbonnand/ovs-toolbox/wiki/Bond-status)
### [8.6) Deleting bond configuration](https://github.com/nbonnand/ovs-toolbox/wiki/deleting-bond-configuration)

## 9) Multicast
### [9.1) Example](https://github.com/nbonnand/ovs-toolbox/wiki/multicast-example)
### [9.2) Test with multicast snooping disabled](https://github.com/nbonnand/ovs-toolbox/wiki/test-without-multicast-snooping)
### [9.3) Multicast snooping configuration](https://github.com/nbonnand/ovs-toolbox/wiki/multicast-configuration)
### [9.4) Test with multicast snooping enabled](https://github.com/nbonnand/ovs-toolbox/wiki/test-with-multicast-snooping)
### [9.5) Per port multicast configuration](https://github.com/nbonnand/ovs-toolbox/wiki/Per-port-multicast-configuration)

## 10) OpenFlow
### ( Documentation in progress !!!!!!)

## 11) Docker
### [11.1) Dockerfile](https://github.com/nbonnand/ovs-toolbox/wiki/Dockerfile)
### [11.2) Container creation](https://github.com/nbonnand/ovs-toolbox/wiki/Container-creation)
### [11.3) Container networking setup](https://github.com/nbonnand/ovs-toolbox/wiki/Container-networking-setup)
### [11.4) Massive container creation with iteration](https://github.com/nbonnand/ovs-toolbox/wiki/massive-container-creation-with-iteration)
### [11.5) Multiple interfaces containers](https://github.com/nbonnand/ovs-toolbox/wiki/multiple-interfaces-containers)
### [11.6) Inspecting a container](https://github.com/nbonnand/ovs-toolbox/wiki/inspecting-a-container)
### [11.7) Stopping, removing containers](https://github.com/nbonnand/ovs-toolbox/wiki/stopping-removing-containers)

## 12) KVM
### [12.1) Launching a KVM VM](https://github.com/nbonnand/ovs-toolbox/wiki/launching-a-kvm-vm)

### ( Documentation in progress !!!!!!)

## 13) Video Tutorials
### [13.1) Open vSwitch vlans](https://github.com/nbonnand/ovs-toolbox/wiki/video-tutorial-01)
### [13.2) Open vSwitch tunnels](https://github.com/nbonnand/ovs-toolbox/wiki/video-tutorial-02)

## 14) Console
### [14.1) Console/transaction logs]( Open://github.com/nbonnand/ovs-toolbox/wiki/console_01)