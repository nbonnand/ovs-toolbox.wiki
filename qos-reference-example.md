## 7.0 QOS reference example

 In this QOS chapter, we're going to implement this [example](http://docs.openvswitch.org/en/latest/faq/qos/) shown in Open vSwitch documentation:

![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/diagqos.jpg)

3 hosts: WorkstationA, WorkstationB, WebServer connected to br0 bridge.

![new port](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qos01.jpg)

* WorkstationA (10.0.0.5) is connected to br0 with port PA (of port number 5 as shown in **a**).
* WorkstationB (10.0.0.6) is connected to br0 with port PB (of port number 6 as shown in **b**).
* WebServer (10.0.0.10) is connected to br0 with port PW (of port number 10 as shown in **w**).

Let's run iperf between WorkstationA and WebServer.

![new port](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/iperf01.jpg)
We can see that without limitation , we can reach 31.9Gbit/s 

Now we want to limit traffic from WorkstationA to WebServer to 10 Mbps and from WorkstationB to WebServer to 20 Mbps. 

First need to define [queues](https://github.com/nbonnand/ovs-toolbox/wiki/queue)
