## 1.7 Proxying commands through a custom script

Let's suppose that we are using a non standard way to reach remote bridge.
We can develop our own wrapper script that will be used as a proxy for all commands sent to remote bridge.

In this example:
* OvS bridge is br0
* It is located on host 192.168.0.18.
* We are using root username to access 192.168.0.18
* ssh daemon is listening on non standard port 30022
* We are using ssh key /home/bonnand/.ssh/id_rsa

Time to write a wrapper script ! ( Save this one into **/usr/local/bin/myssh** ). Feel free to customize it to fit your needs.
This one is written in bash shell. Of course, you can write it in whatever language ( python, perl, ruby, etc...)

```shell
#!/usr/bin/bash

# custom communication profile script example for ovs-tollbox

username=$1
hostname=$2
port=$3

shift 3

# ssh -i <SSH IDENTITY>  -o <SSH OPTION_1> ... -o <SSH OPTION_n> -p <PORT> <USERNAME>@<REMOTE_SERVER> <SHELL COMMAND>
# Dont forget to replace /home/nbonnand/.ssh/id_rsa by your ssh private key path
# $@ parameter is where ovs-toolbox will put commands for remote open-vswitch

ssh -i /home/nbonnand/.ssh/id_rsa -o StrictHostKeyChecking=no -o ConnectTimeout=10 -p $port $username@$hostname $@
```

We are done with the wrapper script. Don't forget to give it execution rights and to test it with simple unix command

```console
[nbonnand@anastelline ~]$ chmod 755 /usr/local/bin/myssh
[nbonnand@anastelline ~]$ /usr/local/bin/myssh root 192.168.0.18 30022 uname -n
anastelline.nexus7.tech
[nbonnand@anastelline ~]$
```

It works !

Now let's create the communication profile in ovs-toolbox.

Press the add profile button **a** and fill the communication profile popup as in ![communication profile popup](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/cust_comm_prof_01.jpg)

* **a** Give a nickname to this communication profile
* **b** Select local if your custom script is local to your computer
* **c** Enable custom script mode
* **d** Enter path of your custom script

Enter space separated arguments that you want to send to your custom script
* **e** username will be root
* **f** remote ip adress where you bridge is located will be 192.168.0.18
* **g** ssh port will be 30022
* **h** the remote bridge name

Save this communication profile by pressing OK.

Note:
* In this example, we have used a script with 3 parameters. There are no limitations on parameters number, as long as your script matches the number of arguments that you are declaring in args fields.

