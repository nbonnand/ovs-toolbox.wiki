## 7.1 Queue configuration

![new port](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/queue01.jpg)

* **a** Go to QOS tab
* **b** Push button to create a new queue, a popup will appear
* **c** Enter 10000000 in max-rate field
* **d** Press Ok
* **e** This queue will be created and shown in the queue table. 

Now repeat the process to create another queue with 20000000 in max-rate field. 
At the end, you should have something like this:
![new port](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/queue02.jpg)

Next we need to define a [QOS](https://github.com/nbonnand/ovs-toolbox/wiki/qos)

