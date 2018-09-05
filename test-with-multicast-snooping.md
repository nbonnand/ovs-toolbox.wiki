## 9.4 Test with Multicast snooping enabled.

### 9.4.1 No listener then multicast is dropped
Let's have again a look at statistics.
![multicastnetwork](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/mcaststats02.jpg)
* **a** Push button to reset time origin for counters calculation. ( Sort of 'clear counters' )
* **b** Wait a little and refresh.

We see that although W01 is still emitting multicast through P01 (**c**), no multicast is forwarded through P02 (**d**) and P03(**e**).

### 9.4.2 One listener
Let's start a multicast listener on W02.
![multicastnetwork](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/mcastiperf02.jpg)
Immediately we can see with wireshark that our listener 10.0.0.2 sends an IGMP packet. ![multicastnetwork](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/mcastwireshark.jpg) 
As we can see, br1 bridge instantly reacts after receiving this IGMP packet.  It enables forwarding of multicast traffic from 10.0.0.1 to W02.

