## 7.0 QOS reference example

 In this QOS chapter, we're going to implement this [example](http://docs.openvswitch.org/en/latest/faq/qos/) shown in Open vSwitch documentation:

3 hosts: WorkstationA, WorkstationB, WebServer connected to br0 bridge.

* WorkstationA (10.0.0.5) is connected to br0 with port PA (of port number 5).
* WorkstationB (10.0.0.6) is connected to br0 with port PB (of port number 6).
* WebServer (10.0.0.10) is connected to br0 with port PW.

We want to limit traffic from WorkstationA to WebServer to 10 Mbps and from WorkstationB to WebServer to 20 Mbps.