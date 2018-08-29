## 6.1 Ingress policing configuration

In this example, we want to apply an ingress policing to P02 port with a rate limiting of 100MB/s and a burst of 110MB/s

![new bridge](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/ingresspolicing.jpg)
* **a** Select ingress policing section.
* **b** Select P02 port
* **c** Enter limit rate
* **d** Enter burst rate
* Push **e** to apply policing parameters. 