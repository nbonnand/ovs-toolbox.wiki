## 1.5 AWS EC2 access profile example

Let's suppose that:
* OvS bridge is br0
* It is located on AWS EC2 18.197.164.250
* We are using ubuntu username to access 18.197.164.250
* We are using ssh key /home/bonnand/.ssh/nicolas_AWS.pem
* Once logged on EC2, we are using sudo to get root privilege
* As we are using EC2 ami ubuntu-xenial-16.04-amd64-server-20180627 (ami-de8fb135)
  * Openflow protocol supported is openflow13, we select openflow13 ( instead of default openflow14 )


Press the add profile button **a** and fill the communication profile popup as in ![communication profile popup](https://github.com/nbonnand/ovs-toolbox/blob/master/images/wiki/comm05.jpg)
