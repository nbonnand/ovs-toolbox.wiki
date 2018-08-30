## 7.4 Associating network traffic and QOS mapid

### 7.4.1 Mapping traffic ingressing port PA with first queue

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosof01.jpg)

* **a** Press this button to undock the Port widget. ( It will be more comfortable to have it in a popup. )
* **b** Select port PA
* Under QOS **c** Select mapid 123 ( **d**)
* **e** Press button to generate an openFlow rule

### 7.4.2 Mapping traffic ingressing port PB with second queue

* **f** Select port PB
* Under QOS **g** Select mapid 324 ( **d**)
* **h** Press button to generate an openFlow rule

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosof02.jpg)