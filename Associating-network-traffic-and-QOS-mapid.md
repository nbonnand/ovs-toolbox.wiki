## 7.4 Associating network traffic and QOS mapid

This operation is usually done manually by setting OpenFlow rules. Here the flow button will generate a simple openFlow rule for you. If you want something more complex, edit this rule in OpenFlow Editor.


### 7.4.1 Mapping traffic ingressing port PA with first queue

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosof01.jpg)

* **a** Press this button to undock the Port widget. ( It will be more comfortable to have it in a popup. )
* **b** Select port PA
* Under QOS **c** Select mapid 123 ( **d**)
* **e** Press flow button to generate an openFlow rule.

### 7.4.2 Mapping traffic ingressing port PB with second queue

* **f** Select port PB
* Select mapid 234 ( **d**)
* **h** Press flow button to generate an openFlow rule.

![qos](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/qosof02.jpg)