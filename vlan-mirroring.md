## 5.3 Vlan mirroring

Let's say we want to mirror to dum001 port
* all vlan 400 traffic


### 5.3.1 Configuration
![port mirror](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/vlanmirroring.jpg)
* **a** Select Mirror section
* **b** Delete any prior mirror configuration
* **c** Enter a name for this new mirror, for example "vlanmirror"
* **d** Enter vlan number: 400  
* **e** Enter "dumm001" in output port and click button 
* Push **f** to create "vlanmirror". You should see it appear in mirror list **g** 

### 5.2.2 Wireshark capture
You can now launch wireshark and have it capture interface dumm01
![wireshark](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/wireshark01.jpg)
