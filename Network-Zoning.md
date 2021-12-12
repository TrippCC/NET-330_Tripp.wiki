# Reasons to segment a network:
* Reduce size of Broadcast Domains
* Restrict unnecessary traffic crossing long distance and/or slow links
* Conserve Public IP addresses with an organized NAT implementation
* Security!

# Network access Risk Matrix

| Firewall-IP allowed | Firewall Ports allowed | Potential Attack IPs | Potential Attack IP’s x Ports|
| --- | --- | --- | --- | 
| Subnet Only | Few | 100’s | 100’s |
| Subnet Only | Many | 100’s | 1,000’s |
| Limited Enterprise | Few | 1,000’s | 1,000’s |
| Limited Enterprise | Many | 1,000’s | 10,000’s |
| Whole Enterprise | Few | 10,000’s | 10,000’s |
| Whole Enterprise | Many | 10,000’s | 100,000’s |
| Internet | Few | 100 millions | 100 millions |
| Internet | Many | 100 millions | billions |

# Network based Defense: Access-Control and Firewalls
Access Control:

* How is the system connected to the network?
   * Not connected to any network (stand-alone)?
      * The best network defense 
   * On a private network (not the Internet)?
      * Highly secure environments (military, utility grid...) may run separate networks
   * On the Internet?
* Use network connections and routing devices to control access to a system

Firewalls:

Layer 4 Firewalls:

* Rules based on Layer 3:
   * IP Addresses of both internal and external computers
      * e.g. allow all external systems to 170.129 (Public).20.101
      * Allow 153.104.15.6 to 170.129 (Public).118.112
      * Allow 153.104.15.0/24 to 170.129 (Public).18.0/24
      * Deny Any to 170.129 (Public).15.0/24
      * And Layer 4 “Port Numbers”
   * Such as Port 80 (HTTP), 443 (HTTPS), 3389 (RDP)
      * e.g. allow all external systems to 170.129 (Public).20.101 on port 80
      * Allow 153.104.15.6:3389 to 170.129 (Public).118.112:3389
      * Allow 153.104.15.0/24 to 170.129 (Public).18.0/24 on port 443
      * Deny Any to 170.129 (Public).15.0/24 on port 3389

Layer 7 Firewalls:

* Newer Firewalls
* Can inspect entire packet – including the data
* Can set rules on layers 3 and 4 plus:
   * Info in the data such as URLs
   * Particular applications, regardless of ports
* Examples:
   * Allow port 80 (HTTP) but block Facebook 
   * Allow port 80 (HTTP) to 170.129 (Public).20.101 but block if URL contains “/admin.php”

# Network Zoning Considerations
Designing networks to improve security by:

* Placing systems with similar security requirements in “zones” protected by firewalls
* These requirements can include:
   * Services they run
   * Who accesses them
   * Who manages them
   * Operational criticality
   * Data they store/process
   * Regulatory requirements

# Cisco Access-Lists

Two-Step Process
1.  In global config mode – use ip access-list command to create list

2. Apply list to interface with ip access-group command
   * Interface config mode
   * Specify in or out.
   * Does list apply to packets entering interface (in) or leaving interface (out)
Step 1
* Standard is: ip access-list standard name_of_list
   * Then rules: permit/deny ip_address wildcard_mask
* Extended: ip access-list extended name_of_list
   * Rules: 
     permit/deny protocol source_ip wc_mask dst_ip wc_mask (port)

See Week 11 slides for examples on how to set them up on Packet Tracer

# Access-List Gotchas

1. Rules applied in order – top to bottom

2. Hidden “Deny all” by default: 
   * When access lists are applied to an interface, a default “deny all all” is applied at the bottom
   * So, must apply a “permit any” at the end of your list if appropriate

3. Regular ACLs cannot be reordered: Must delete and recreate if order is messed up

4. Watch your INs/OUTs: Think of the packet flow. IN is entering the interface, OUT is leaving the interface
