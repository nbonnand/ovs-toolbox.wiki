## 11.5 Multiple interfaces containers

It's possible to create containers with multiple interfaces and multiple ip addresses and routes associated with each interface.

Let's look at the following example, where our container will have interfaces eth0, eth1 and eth2.
 
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockernetmulti02.jpg)
* **a** Button was used 3 times to create eth0, eth1 and eth2
* **b** interface eth0 ( currently selected )
* **c** interface eth1 
* **d** interface eth2
* **e** In the right panel, you can see ip addresses and routes associated with currently selected interface. 
Associated with eth0, we have an ipv4  192.168.100.1/24 and a default route 192.168.100.254.

![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockernetmulti03.jpg)
Associated with eth0, we have


![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockernetmulti03.jpg)
Here you can see ip addresses and routes associated interface eth2.
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockernetmulti01.jpg)