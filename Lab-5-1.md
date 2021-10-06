## Configuring NAT Routing:

### Setting NAT interfaces:

in the config terminal assign the interfaces ip's 

(config)#interface FastEthernet 0/0
(config-if)#ip address x.x.x.x 255.255.255.0
(config-if)#no shutdown

### Once initial configuration is done, you must set ip routes:

(config)#ip route 10.0.0.0 255.255.0.0 20.0.0.1
                   ^ request ^mask      ^where to forward it to
### Configuring Static NAT
Define inside and outside on the interfaces
(config)#interface fastEthernet 0/0
(config-if)#ip nat inside
(config-if)#exit
(config)#interface fastEthernet 0/1
(config-if)#ip nat outside
(config-if)#exit

### Creating Static Rule

ip nat inside source static 10.0.0.2 50.0.0.1

This rule means that the first ip can be accessed buy the use of the second ip

