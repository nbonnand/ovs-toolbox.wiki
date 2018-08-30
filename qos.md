## 7.2 QOS configuration

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qos02.jpg)
* **a** We are still in QOS tab
* **b** Press button to create a new QOS
* **c** In the popup, select "linux-htb"
* **d** In max rate, enter 1000000000
* **e** Press Ok to create QOS.

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qos03.jpg)
* **f** After creation, a QOS with a QOS UID will be shown in the QOS table, with type linux-htb (as shown in **g**) and rate 1000000000 (as shown in **h**).
* **i** Please note, that currenly NO queues are linked to this QOS. 
It will be the purpose of next chapter: ["mapping QOS with queues"](https://github.com/nbonnand/ovs-toolbox/wiki/Mapping-QOS-with-queues).
