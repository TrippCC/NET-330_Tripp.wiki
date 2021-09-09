### **To Start in the CLI use:**
> enable 

> config terminal

> or (Depending on what you want to configure)

> config interface

> Note: you will know what mode you are in by looking at the CLI, should say something like (config), (config-if), (config-if-range) etc.

### **Command to Create VLan in CLI:**

> Note: you have to be in the config mode on the switch you want the Vlan on

> (config)#vlan vlan-id(this is where you would put the vlan id such as Skiff 100)

> (config-vlan)#name name(this is where you would put the name of the vlan)

### **Command to Configure Multiple Ports at One Time:**

> (config)#interface range FastEthernet 0/x-y 

### **Command to Assign the Vlan to the Previous Ports Defined:**

> (config-if-range)#switchport access vlan x 

### **Command to Turn on Routing on Multilayer Switches:**

> (config)#ip routing 

### **Command to Bring you into the Vlan Interface Config Mode:**

> (config)#interface vlan 100 

### **Command to Set the Given IP address for the IP address (10.25.100.1) for the Previous Vlan (vlan 100) on the Routing Switch:**

> (config-if)#ip address 10.25.100.1 255.255.255.0 

> NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan

