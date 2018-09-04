## 8.3 Bond verification

### 8.3.1 Bond configuration verification
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/bondb1verif.jpg)
* **a** Select bridge br1
* **b** You should now see a port "B1" with 2 subinterfaces (**c**) rattached to it.
* **d** Bond params you have chosen during B1 creation should be displayed.

### 8.3.2 network topology verification
* Select plotnetcfg tab and press refresh.
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/bondplotnetcfg.jpg)
This automatically generated plotnetcfg graph may be difficult however you can see that B1 from switch br1 and 22 from switch br2 are connected by 2 different paths
* **a** first path through veth pair p12a-p21a
* **b** second path through veth pair p12b-p21b
