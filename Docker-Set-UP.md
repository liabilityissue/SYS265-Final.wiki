**Cabling**
* Make sure to put on LAN cable

**Commands**
* sudo vi /etc/netplan/01-network-manager-all.yaml [settings inserted below]

![Docker settings](https://github.com/JuliaLightCNCS/SYS265-Final/assets/112506832/29ae4956-c304-4c38-a24a-ee2d8da4fe13)

* sudo netplan apply
* ip a
* ip route show
* hostnamectl set-hostname [insert hostname]
* hostnamectl

**Installing Docker**
* sudo apt update
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
* sudo apt install docker-ce
* sudo systemctl status docker

**IP Address**
* 172.16.1.5