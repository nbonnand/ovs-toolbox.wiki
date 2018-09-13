## 12.1 Launching a new KVM vm

## 12.1.0 Main settings configuration
![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/kvm01.jpg)
* **a** Go to KVM tab
* **b** Go to virt-install tab
* **c** Enter VM name
* **d** Enter VM memory
* **e** Enter VM vcpu

## 12.1.1 Disk image configuration
* **f** In order to define disk config, you can press ![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/plusbox.jpg).

A popup **virt disk wizzard** will guide you to enter disk parameters ( press **g** if you want to directly create a new disk entry without wizzard help ):
![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/kvmdisk.jpg).

* **h** Main VM disk has been defined as a qcow2 file located at /home/vm/asav01.qcow2
* **k** cdrom disk has been defined as an iso file located at /home/vm/asav_day0-iso. 
( This iso file is used for first time configuration of an ASv firewall. It contains initial configuration )

## 12.1.2 Network configuration
* **m** In order to define network config, you can press ![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/plusbox.jpg).

A popup **virt network wizzard** will guide you to enter network parameters ( press **n** if you want to directly create a new network entry without wizzard help ):
![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/kvmnet.jpg).
<br/>
Here with have chosen 'openvswitch bridge' mode, because we want this new ASA interface to be connected to OvS. The OvS port will be created with name 'asav01-cons' on bridge 'br0'.
Our ASAv will be provided with 3 interfaces:
* **o** asav01-cons for console interface
* **p** asav01-0 for gigabitethernet0 interface
* **q** asav01-1 for gigabitethernet1 interface
* **l** Each of them will be on OvS bridge br0 

## 12.1.3 Addition configuration
Now we have few more options to configure. 
* **r** Push ![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/plus.jpg) in order to create a new entry **s** and its value **t**. There is no wizzard editor , however please note that autocompletion will guide you for option name selection **s**.

## 12.1.4 Launching VM
**u** When you are done with options configuration, press ![kvm](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/validate.jpg) to create and launch VM.
