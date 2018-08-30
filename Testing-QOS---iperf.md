## 7.6 Testing QOS - iperf 

We are not done ! There is a last thing we need to do!! We need to apply QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 to egress port PW.

### 7.6.1 iperf test from WorkstationA to WebServer

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/iperf02.jpg)

Iperf from WorkstationA to WebServer shows that traffic is now limited to 10 Mb/s (iperf shows 11.3 Mb/s. )

### 7.6.1 iperf test from WorkstationB to WebServer

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/iperf03.jpg)

Iperf from WorkstationA to WebServer shows that traffic is now limited to 10 Mb/s (iperf shows 20.7 Mb/s.)