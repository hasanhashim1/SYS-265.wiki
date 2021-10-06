1. configure networking and netplan on your ubuntu system:
* To design a static IP address on your Ubuntu server you need to discover and change an important netplan network setup document. See the above segment for all conceivable Netplan design record areas and structures.
* To set your organization interface ens66 to static IP address 10.0.5.12 with gatway4 10.0.5.2 and DNS server as 10.0.5.5.
When prepared apply the new Netplan setup changes with the accompanying orders: $ sudo netplan apply

* Sudo stands for "super user do" and it permits you to lift your present user record to have root advantages for a brief time.
3. some of the frequently used docker commands you have been exposed to: 
* docker --version
* docker pull httpd
* docker images
* docker run -it -d httpd
* docker ps
* docker rm
* docker network ls