

## 1.1 Purpose of a communication profile



You need to tell where is the OvS bridge you want to manage. Is it on localhost ? Is it on a remote host ? What is the host ip address ? How to to access it ? With ssh ? With paramiko ? With which ssh key ? With which username ? Is sudo needed ?

![Communication profiles main tab](https://github.com/nbonnand/ovs-toolbox/blob/master/images/wiki/comm01.jpg)


## 1.2 Example with a remote host

Let's suppose that:
* OvS bridge is br0
* It is located on host 192.168.0.18.
* We are using root username to access 192.168.0.17
* We are using ssh key /home/bonnand/.ssh/id_rsa

