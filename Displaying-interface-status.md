## 2.4 Displaying interface status and stats
In this example, we have a Cisco virtual ASA firewall connected to br0.

This ASAv has 3 ports asav01-0, asav01-1 and asav-cons

We want to display status of port asav01-0.

* **a** Select port asav01-0
* **b** Select 'IF' section

Various informations are going to be displayed in **c** about this interface.
In some case, you will get some external information in **d** ( Here you can see information about KVM VM ASAv is running in like VM uuid, mac address of VM, etc... Information that match those that you can see with KVM virsh dumpxml command. )
![interface information ](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ifstatus.jpg)


* **e** By pressing e, you will get a pop with traffic statistics of all currently selected ports. 
![if stats01](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ifstats01.jpg)
* **e1** shows the stats
* **e2** Use these buttons to chose between absolute and relative counters.
* **e3** Use these buttons to select what unit you want counters to be displayed with.
* **e4** Use these buttons to show or hide counter columns

![if stats02](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ifstats02.jpg)
* **b1** Select b1 to display absolute counters
* **b2** Select b2 to display relative counters since last reset
* **b3** Select b3 to display relative counters per second since last reset
* **b4** Push b4 to reset counters
* **b5** Push b5 to refresh
