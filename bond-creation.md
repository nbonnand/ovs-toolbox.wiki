## 8.2 Bond creation

### 8.2.1 Bond B1 creation
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/bondb1.jpg)
* **a** Select bridge br1
* **b** Select "Ports" tab
* **c** Enable "Display host interfaces"
* **d** Refresh display
* **e** Select "Bond" tab
* **f** Under _HOST
* **g** select p12a interface
* **h** and select ( CONTROL-click) p12b interface. ( Both need to be selected )
* **m** Enter a Bond name: B1
* **n** Select Active-backup
* **o** Select Active
* **p** Validate to create Bond B1
 

### 8.2.2 Bond B2 creation
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/bondb2.jpg)
* **q** Select bridge br2
* **r** Refresh display
* **s** Under _HOST
* **t** select p21a interface
* **u** and select ( CONTROL-click) p21b. (Both need to be selected )
* **v** Enter a Bond name: B2
* **w** Select Active-backup
* **x** Select Active
* **y** Validate to create Bond B2