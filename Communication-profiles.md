# 1 Communication profiles

## 1.1 Purpose of a communication profile

You need to tell where is the OvS bridge you want to manage. Is it on localhost ? Is it on a remote host ? What is the host ip address ? How to to access it ? With ssh ? With paramiko ? With which ssh key ? With which username ? Is sudo needed ?

![Communication profiles main tab](https://github.com/nbonnand/ovs-toolbox/blob/master/images/wiki/comm01.jpg)

* **a** Add new profile
* **b** Edit selected profile
* **c** Delete selected profile
* **d** Test selected profile by running a shell command on given host
* **e** Load profiles from file
* **f** Save all profiles to file
* **g** Delete all profiles
* **h** nickname of current profile 
* **i** ip/hostname of current profile
* **j** bridge of current profile
* **k** Add new bridge ( using value in 'j' field )
* **l** Display current bridge uid and status
* **m** Search for bridges on current profile host
* **n** Open output/error window
* **o** Selected communication profile

## 1.2 [ssh host access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/comm_profile_ssh)


## 1.3 [sudo access profile example](https://github.com/nbonnand/ovs-toolbox/wiki/sudo-access-profile-example)


## 1.4 Example with a remote host reachable by paramiko with login/password

Let's suppose that:
* OvS bridge is br0
* It is located on host 192.168.0.18.
* We are using paramiko ssh implementation with login and password to reach 192.168.0.18.

![comm profile paramiko](https://github.com/nbonnand/ovs-toolbox/blob/master/images/wiki/comm04.jpg)