# VLANs
Emulations of a standard LAN that allows data transfer to take place without traditional physical restraints placed on a network. This is a set of devices that belong to an administrative group and they are used to constrain broadcast traffic.\
* Define broadcast domain is the set of all devices that will receive broadcast frames originating from any device within the set
* Broadcast domains are typically bound by routers since routers do not forward broadcast frames
* VLANs are logically based and not physical, making them flexible
* SSIDs are essentially wireless VLANs\
**VLANs and Layer 3**
Traffic cannot pass directly to another VLAN unless you use routers or Layer 3 switches
* VLANs are an implementation of VLSM (Variable Length Subnet Mask)
**VLANs and Switch Interfaces**
* Switch ports must be configured
  * Two types:
    * Access port: For end-devices, can be assigned to a single VLAN
    * Trunk port: Can carry multiple VLANs and connect switches
      * Trunk ports tag packets with a VLAN ID
      * Tags must be consistent across switches
