All the routers that you want to communicate with each other have to be on the same area
in the CLI you want to be in config mode

Use Command:

router ospf 1

then use:

network network_address subnet_mask area 0

the network_address variable will be replaced with the network ID's that are directed connected to the router you are performing this on.

