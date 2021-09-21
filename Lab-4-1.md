### How to Create pools

go to dhcp server

click services > dhcp 

Make sure you turn the service on

For each pool you need to give the vlan name, default gateway, dns (if you have one), start ip (the first ip that you want to start the hosts with), the subnet mask and the max users

then press add

### ServerPool

this is the default vlan

we used this vlan to just put the dhcp server on

You usually want to change the pool information in the dhcp pools to align with your network

additionally you have to make sure that you enable it in the CLI otherwise it won't be useable 

for the switches that are using the default vlan (serverPool in this case), in CLI:

 >enable

#config terminal

(config)#interface vlan vlan ID 

no shutdown

### Assigning Helper address

This is going to be on your multilayer switch

you have to go into each vlan interface and set the helper address:

config terminal

(config)#interface vlan 1

(config-if)#ip helper-address X.X.X.X 255.255.255.0 (netmask)

