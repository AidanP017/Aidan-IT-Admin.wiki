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
The last configurations that I made were on the PCs within each network. Referencing the 



1.	Add a layer 3 switch (3560-24PS).
2.	Add 11 layer 2 switches (2960).
3.	Add PCs for each layer 2 switch.
4.	Connect the PCs to the layer 2 switches via copper straight-through cables.
5.	Connect the layer 2 switches to the layer 3 switch via copper straight-through cables.
6.	Configure VLANs 1-11 on the layer 3 switch.
7.		en
8.		conf t
9.		vlan #
10.		exit
11.		interface vlan #
12.		ip address 192.168.#.1 255.255.255.0
13.		no shutdown
14.		exit
15.	Configure IP routing on the layer 3 switch.
16.	Configure interfaces to layer 2 switches as trunk ports.
17.		interface range fa0/1 - 11
18.		switchport trunk encapsulation dot1q
19.		switchport mode trunk
20.		end
21.	Configure each layer 2 switch.
22.		en
23.		conf t
24.		vlan #
25.		exit
26.		int fa0/#
27.		switchport mode access
28.		switchport access vlan #
29.		exit
30.		int fa0/#
31.		switchport mode trunk
32.		exit
33.	Add respective IP addresses, subnet masks, and default gateways to each PC.
34.		Desktop > IP Configuration
35.		IPv4 Address: 192.168.#.#
36.		Subnet Mask: 255.255.255.0
37.		Default Gateway: 192.168.#.1
38.	Test connectivity by pinging between networks. Should work successfully.