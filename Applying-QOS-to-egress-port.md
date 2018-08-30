## 7.5 Applying QOS to egress port

We are not done ! There is a last thing we need to do!! We need to apply QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 to egress port PW.

### 7.5.1 applying QOS

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosegress01.jpg)
* **a** In the port popup select port PW (** b**)
* **c** Select QOS tab
* **d** Select QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782
* **e** Push button ![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosegress02.jpg)

### 7.5.2 Verifying

In order to check, to which egress port a QOS is applied, do the following:

![qosout](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosout01.jpg)
* **f** Select QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782
* **g** Push button ![magnifier](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/magnifier.jpg)
* A popup **Output** (see **h**) appears and ports where QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 is applied are listed.
* **i** Here, whe can see it is applied only on port PW. This is what we want, we can close Output popup.

In next chapter, we are going to test this QOS with iperf: [Testing-QOS-iperf](https://github.com/nbonnand/ovs-toolbox/wiki/Testing-QOS---iperf)