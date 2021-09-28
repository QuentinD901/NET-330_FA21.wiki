## Week 1 

## Week 2 - Subnet Design
* Commands to Navigate Modes on Switch
  * enable 
  * config (t)
  * interface
  * CTRL + SHFT + 6: breaks out of a timeout if the switch/router is not enabled
  * copy run start: saves config

* Creating VLANS
  * vlan: creates a vlan and enters config mode 
  * switchport access vlan: sets the VLAN that the interface belongs to
  * switchport access: assigns this port to a VLAN
  * switchport mode
  * switchport trunk
  * switchport access
  * interface range FastEthernet 0/x-y: let's you configure multiple ports at one time
  * switchport access vlan x: defines the vlan for all ports in the range
  * ip address 10.25.100.1 255.255.255.0: sets the ip address of 10.25.100.1 for vlan 100 on a routing switch

* Routing
  * ip routing
  * interface vlan ID

## Week 3 - DHCP & Packet Tracer 
  * Create Pools
    * In server, Services > Enable DHCP
    * Create a new Pool for each VLAN and add info (DG, DNS, start IP, subnet, max users, and TFTP)

  * Working with serverPool
    * serverPool is default and cannot be removed

  * Assigning IP Helper
    * on proper switch for each VLAN do:
      * config t > interface VLAN _VLAN ID_ 
      * ip helper-address _IP of DHCP_

  * Issues
    * None for lab 3-3
## Week 4 

## Week 5 

## Week 6 

## Week 7 

## Week 8 

## Week 9 

## Week 10 

## Week 11

## Week 12

## Week 13 

## Week 14

## Week 15

## Week 16

