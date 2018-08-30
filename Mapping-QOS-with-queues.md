## 7.3 Mapping QOS with Queues

### 7.3.1 Mapping together qos and first queue

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap01.jpg)
* **a** We are still in QOS tab
* **b** Select queue 4f4f439c-271b-4fef-b52e-2e5d6ca9b82f in queues table
* **c** Select QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 in QOS table
* **d** Push button ![qos2](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap05.jpg) and a popup "Add queue in QOS" will appear. In this popup, you will see both QOS and Queue UUID that you have selected.
* **e** Enter a unique mapid for this association ( for example 123 )
* **f** Press OK to validate.

You should now have something similar to this:

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap02.jpg)

In the QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 (**g**) , we can now see that a queue as been added in the form mapid=queue ( see **h** )

### 7.3.2 Mapping together qos and second queue

Repeat the same process to map the second queue 1b7e5a8b-6f1e-424c-af09-18c1120c7d73 to the same qos 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 with map id 234

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap03.jpg)
* **m** Select queue 1b7e5a8b-6f1e-424c-af09-18c1120c7d73 in queues table
* **n** Select QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782 in QOS table
* **o** Push button ![qos2](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap05.jpg) and a popup "Add queue in QOS" will appear. In this popup, you will see both QOS and Queue UUID that you have selected.
* **p** Enter a unique mapid for this association ( for example 234 )
* **q** Press OK to validate.

At the end, verify that both queues are referenced with their respective mapid under QOS 50c7a9a6-9a7b-4c0a-8711-832ee3d26782

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosmap04.jpg)

Will see in next chapter how to associate what network traffic with what qos mapid: [Associating network traffic and QOS mapid](https://github.com/nbonnand/ovs-toolbox/wiki/Associating-network-traffic-and-QOS-mapid)