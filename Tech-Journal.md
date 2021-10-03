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

## Week 3 - DHCP & PT 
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

## Week 4 - Networking in PT
  * Notes on Designing a Small Enterprise Network
    * Plan twice, implement once! Make sure all IPs, VLans, subnets, etc are properly layed out before implementing
    * Borders are useful in PT to help keep a picture of what goes where
    * Useful commands:
      * interface range FastEthernet 0/x-y: let's you configure multiple ports at one time
      * switchport access vlan x: defines the vlan for all ports in the range
      * ip address 10.25.100.1 255.255.255.0: sets the ip address of 10.25.100.1 for vlan 100 on a routing switch

  * Issues
    * MAKE SURE **IP HELPER-ADDRESS** is used! (ip helper-address _DHCP's IP_)

## Week 5 - NAT & PAT
  * Lab 5-1: Static NAT
    * Setting NAT interface - Must be in the specific interface
      * Inside:
        * ```bash
          ip nat inside
      * Outside: 
        * ```bash
          ip nat outside

    * Commands For Static NAT
      * ```bash 
        ip nat inside source static Private IP Public IP
      * example: 
      * ```bash 
        ip nat inside source static 10.0.0.2 50.0.0.1

  * Lab 5-2: PAT
    * Commands to Configure PAT:

      * Creates an address pool named "test" for the Public IPs that the 192.168.0.X can use (they share ONE IP)
        * ```bash 
          ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

      * Creates an Access List that specifies which client can use the Public IP created above    
        * ```bash 
          access-list 1 permit 192.168.0.0 0.0.0.255

      * Assigns the Pool and Access List to the interface with NAT
        * ```bash 
          ip nat inside source list 1 pool test overload

      * Assigns NAT Inside (Must be in private interface)
        * ```bash 
          ip nat inside 


      * Assigns NAT Outside (Must be in private interface)
        * ```bash 
          ip nat outside 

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

