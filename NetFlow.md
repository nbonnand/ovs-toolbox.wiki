## 3.1 Graphing with NetFLOW and NTOP

I have a running NTOP server with a NetFLOW collector listening on 192.168.0.18 port 62000 and want to graph network traffic of br0 bridge.

 

![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/netflow.jpg)
* **a** Select Flows tab
* **b** Select NetFLOW tab
* **c** Enter ip and port of distant NTOP server
* **d** Validate. A UUID should appear in **e** !

With 2 docker containers (10.0.0.2 and 10.0.03) attached to br0, let's generate some traffic on br0 with iperf. 

The result can be seen on NTOP interface:
![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ntop03.jpg)


Here are some details on how to basically configure NTOP NetFLOW collector:
![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ntop04.jpg)
* **h** Select Configure
* **i** Enter listening port for collector

* If you want to delete, NetFlow configuration from your current OvS bridge, press **g**
