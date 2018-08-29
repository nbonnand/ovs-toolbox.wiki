## 3.1 Graphing with NetFLow and NTOP

I have a running NTOP server with a NetFlow collector listening on 192.168.0.18 port 62000 and want to graph network traffic of br0 bridge.

 

![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/netflow.jpg)
* **a** Select Flows tab
* **b** Select NetFlow tab
* **c** Enter ip and port of distant NTOP server
* **d** Validate. A UUID should appear in **e** !

With 2 docker containers (10.0.0.2 and 10.0.03) attached to br0, let's generate some traffic on br0 with iperf. 

The result can be seen on NTOP interface:
![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ntop03.jpg)


Here are some details on how to basically configure NTOP NetFlow collector:
![sflow](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ntop04.jpg)
* **f** Select Configure
* **g** Enter listening port for collector