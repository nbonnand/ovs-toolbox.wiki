## 1.6 AWS EC2 RedHat access profile example

Let's suppose that:
* OvS bridge is br0
* It is located on AWS EC2 18.185.49.221
* We are using ssh key /home/bonnand/.ssh/nicolas_AWS.pem
* As we are using EC2 ami amazon linux 2 amzn2-ami-hvm-2.0.20180622.1-x86_64-gp2 (ami-7c4f7097). It's a RedHat-like OS.
  * As Openflow max protocol version supported is openflow13, we select openflow13 ( instead of default openflow14 )
  * We need to use ec2-user username for ssh login to 18.197.164.250. **( Please note that the username is not the same as for ubuntu OS !!!)**
  * Once logged on EC2, we need to use sudo to get root privilege
  * We need to use no-stats python workaround because --no-stats options doesn't exist for ovs commands in this Open vSwitch release.

Fill the communication profile popup as in ![communication profile popup](https://github.com/nbonnand/ovs-toolbox/blob/master/images/wiki/comm06.jpg)
