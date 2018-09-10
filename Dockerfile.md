## 11.1 Dockerfile

If you don't have any docker image, you can build one with a dockerfile.
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockerfile01.png)
* **a** Select "Docker" tab
* **b** Select "Docker image" tab
* **c** Push button to add line to Dockerfile table.
* **z** If you want a dockerfile template you can import one with this button.
* **d** Fill this table following dockerfile usual syntax. First column is for dockerfie commands (Begin to type, command autocompletion will help you...). Second column is for dockerfile command arguments.
```dockerfile
FROM docker.io/fedora
RUN dnf -y update iproute \
	   openssh-clients \
	   wget \
	   curl \
	   iputils \
	   traceroute \
	   iperf \
	   wireshark \
	   tcpdump \
	   procps-ng \
	   scapy \  
  	   net-tools \
	   lsof \	
	   lighttpd
RUN dnf -y install iproute \
	   openssh-clients \
	   wget \
	   curl \
	   iputils \
	   traceroute \
	   iperf \
	   wireshark \
	   tcpdump \
	   procps-ng \
	   scapy \
	   net-tools \
	   lsof \		
	   lighttpd
RUN setcap cap_net_raw,cap_net_admin+p /usr/bin/ping
#EXPOSE 80
#EXPOSE 5001
CMD ["/bin/bash"]
```
* **e** Give a name to tag this image 
* **f** Press button to create image.
* **w** Note that you can save your dockerfile to a file in order to reuse it another time.
![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockerfile02.png)

A popup will appear to inform you about the docker image logs file location. Validate to acknowledge. As image creation can take a long time, it can be a good idea to watch these logs carefully. ( Suggestion: Go into a terminal and do a **tail -f** of the given log file path)

![diag](https://github.com/nbonnand/ovs-toolbox/blob/master/src/wiki/dockerfile03.png)
* **g** Refresh Docker image list ( several times if needed )
* **h** After a while you should see your freshly built docker image.