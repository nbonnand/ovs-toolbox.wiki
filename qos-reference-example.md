## 7.0 QOS reference example

 In this QOS chapter, we're going to implement this [example](http://docs.openvswitch.org/en/latest/faq/qos/) shown in Open vSwitch documentation:

3 hosts: WorkstationA, WorkstationB, WebServer connected to br0 bridge.
* WorkstationA is connected to br0 with port PA.
* WorkstationB is connected to br0 with port PB.
* WebServer is connected to br0 with port PW.

We want to limit traffic from WorkstationA to WebServer to 10 Mbps and from WorkstationB to WebServer to 20 Mbps.