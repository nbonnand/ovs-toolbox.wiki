## 0.1 IHM main menu

Here is a brief overview of ovs-toolbox IHM.

![Communication profiles main tab](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/overview.jpg)
* **a**  **COMM** menu: configuration of method (ip, login, ssh, sudo, etc..) to access hosts where your Open vSwitch bridge are located.
* **b**  **Ports** menu: all "per port" configuration ( vlan, trunk, mirror, multicast, qos, bonding, stp,..)
* **c**  **Mcast** menu: global multicast configuration
* **d**  **STP** menu: global spanning tree configuration ( STP or RSTP )
* **e**  **Flows** menu: NetFlow, SFlow, IPFIX configuration
* **f**  **QOS** menu: QOS configuration ( queues creation, qos creation,..)
* **g**  **OpenFlow** menu: Edition of OpenFlow rules
* **h**  **Bridge** menu: Configuration of "Bridge" table.
* **j**  **SSL** menu: Configuration of "SSL" table
* **k**  **Controller** menu: Configuration of "Controller" table
* **l**  **Manager** menu: Configuration of "Manager" table
* **m**  **Open vSwitch** menu: Configuration of "Open vSwitch" table
* **n**  **Plotnetcfg** menu: graphic diagram of host network with plotnetcfg
* **o**  **Docker** menu: manage your docker containers and images and connect them to your bridge.
* **p**  **KVM** menu: manage your VMs and connect them to your bridge.
* **q**  **IP** menu: access to common iproute2 tools.
* **r**  **File** menu: quit ovs-toolbox
* **s**  **View** menu: customize IHM ( font and icons size, IHM colors )
* **t**  **About** menu: licensing documentation 
* **u**  **Communication profile bar** In order to remind you, what host you are currently logging to, what OvS bridge you are accessing.
* **x**  **Console Button** This button gives you access to Console popup where you can log  openvswitch/kvm/docker/iproute commands and errors
