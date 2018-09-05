## 9.3 Multicast snooping configuration

Let's configure multicast snooping.
![multicastnetwork](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/mcastconfig.jpg)

* **a** Select MCAST tab
* **b** Enable Multicast snooping
* **c** Enter 300 for Mulicast snooping ageing. It means that if any receiver who doesn't send any IGMP will be forgotten after 300 sec. ( By the way, 300 is the default for this parameter. ) 
* **d** IMPORTANT! Enable "disable flooding of unregistred" like on above screenshot.
* **e** Apply parameters.

