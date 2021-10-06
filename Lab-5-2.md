## Configuring PAT

See lab 5-1 for setting "inside" and "outside" interfaces

### Create address pools:

(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
                      ^1       ^2                            
1: Name of the address pool
2: The IP address that all the clients on the inside of the network will appear as outside the network

### Create access-list 

(config)#access-list 1 permit 192.168.0.0 0.0.0.255 

This command creates an access-list and allow all of the ip addresses from 192.168.0.0-192.168.0.255 to use the public ip address

### Assign pool and access rule to interface

(config)#ip nat inside source list 1 pool test overload

basically saying that access-list 1  can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". 

### Verifying that is working

 # show ip nat translations

remember that you must generate something for it to show. Ping something outside the network!

### Troubleshooting tips

Simulation mode is very important when doing this you will be able to see where your packets are going and why they are behaving in certain ways.


