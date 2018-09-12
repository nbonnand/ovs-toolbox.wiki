## 11.4 Massive container creation with iteration

### 11.4.1 Method with $$ placeholder pattern
When we need to create several container, it can be tedious to manually name each OvS port, to define each ip, each OpenFlow port number, each mac address, fortunately you can write a template with $$ placeholder pattern and iterate.

In this example, we want to launch 4 containers, with following network parameters

| Name | Mac eth0 | ip eth0 | ofport | vlan | gateway |
| -- | -- | -- | -- | -- | -- |
| ALP04 | aa:00:00:00:00:04 | 192.168.100.4 | 1004 | 100 | 192.168.0.254 |
| -- | -- | -- | -- | -- | -- |
| ALP05 | aa:00:00:00:00:05 | 192.168.100.5 | 1005 | 100 | 192.168.0.254 |

![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/.jpg)