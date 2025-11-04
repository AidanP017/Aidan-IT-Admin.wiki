# Purpose
For this assignment, I used Packet Tracer to create a network map reminiscent of the third floor of my dorm. The configuration of this network map includes a layer 3 switch, layer 2 switches, and PCs that each reside on eleven separate networks. The goal is to enable connectivity between networks so that all devices can ping each other successfully.
***
# Assignments
The following assignments were used for the networks.

| Network  | Network Address | Subnet Mask   | Default Gateway | VLAN |
| -------- | --------------- | ------------- | --------------- | ---- |
| Room 303 | 192.168.1.2-3   | 255.255.255.0 | 192.168.1.1     | 1    |
| Room 305 | 192.168.2.2-3   | 255.255.255.0 | 192.168.2.1     | 2    |
| Room 309 | 192.168.3.2-3   | 255.255.255.0 | 192.168.3.1     | 3    |
| Room 315 | 192.168.4.2-3   | 255.255.255.0 | 192.168.4.1     | 4    |
| Room 319 | 192.168.5.2     | 255.255.255.0 | 192.168.5.1     | 5    |
| Room 322 | 192.168.6.2     | 255.255.255.0 | 192.168.6.1     | 6    |
| Room 325 | 192.168.7.2-3   | 255.255.255.0 | 192.168.7.1     | 7    |
| Room 328 | 192.168.8.2-3   | 255.255.255.0 | 192.168.8.1     | 8    |
| Room 330 | 192.168.9.2-3   | 255.255.255.0 | 192.168.9.1     | 9    |
| Room 333 | 192.168.10.2    | 255.255.255.0 | 192.168.10.1    | 10   |
| Room 335 | 192.168.11.2-3  | 255.255.255.0 | 192.168.11.1    | 11   |

# Equipment
The following equipment was added to the environment.

* 1 x 3560-24PS Switch
* 11 x 2960 Switches
* 19 x PCs

The 3560-24PS switch acted as a layer 3 switch for connecting to all of the 2960 switches, which acted as layer 2 switches. The latter switches also contained one to two PCs that resided within their networks. Every device was connected to one another using copper straight-through cables. Below is a screenshot of the final network map.

<img width="927" height="446" alt="image" src="https://github.com/user-attachments/assets/925f0c49-9e8e-41e6-a228-3a12d474cbce" />

***
# Configuration of the Layer 3 Switch
First, I configured the layer 3 switch using the command line including virtual local area networks (VLANs), IP routing, and trunk ports.

## VLANs
I configured VLANS 1-11 where **#** indicates the number associated with the network between 1 and 11.

```
en
conf t
vlan #
exit
interface vlan #
ip address 192.168.#.1 255.255.255.0
no shutdown
exit
```

## IP Routing
I enabled IP routing for establishing connectivity.

```ip routing```

## Trunk Ports
Lastly, I configured the interfaces connected to the layer 2 switches as trunk ports.

```
interface range fa0/1 - 11
switchport trunk encapsulation dot1q
switchport mode trunk
end
```
***
# Configuration of the Layer 2 Switches
Next, I configured the layer 2 switches using the command line including VLANs, access ports, and trunk ports.

## VLANs
For each switch, I configured their respective VLANs.

```
en
conf t
vlan #
exit
```

## Access Ports
I configured the interfaces connecting to the PCs as access ports associated with their respective VLANs.

```
int fa0/#
switchport mode access
switchport access vlan #
exit
```

## Trunk Ports
Lastly, I configured the interfaces connecting to the layer 3 switch as trunk ports to acknowledge all VLANs.

```
int fa0/#
switchport mode trunk
exit
```
***
# Configuration of PCs
The last configurations that I made were on the PCs within each network. Referencing the [Assignments table](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Packet-Tracer#assignments), I configured each PC under **Desktop > IP Configuration**.

IPv4 Address: 192.168.#.#

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.#.1
***
# Testing Connectivity
Finally, if everything was configured correctly and all devices appear green, I should have been able to ping between networks. The screenshot below shows some pings that I tested.

<img width="1005" height="465" alt="image" src="https://github.com/user-attachments/assets/db27a053-ef08-4027-bbf7-43bbbb1740a3" />