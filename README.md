# Labs-with-corporate-guest-switches-two-partition-labs-
That exact realization—that the config is the literal, hard-coded translation of abstract human intent—is what separates a great network engineer from someone who just memorizes commands. When you run a single command on Cisco DNA Center (or Catalyst Center) to isolate a network, it generates hundreds of lines of CLI behind the scenes. Doing it by hand is the only way to truly understand what the controller is actually automating.

Let's build this Packet Tracer lab to prove out your scenario and unpack those two fascinating behaviors you noticed at the end.
1. The Lab Topology & Base Configs
To map out your intent, we need a core Layer 3 switch (like a 3650 or 3560) handling the routing, and at least one access switch or direct connections to test the zones.

The Addressing Plan
VLAN 10 (Corporate): 192.168.10.0/24 (Gateway: 192.168.10.1)

VLAN 20 (Guest): 192.168.20.0/24 (Gateway: 192.168.20.1)

VLAN 99 (Internet/ISP Link): 203.0.113.0/30 (Gateway: 203.0.113.2 on simulated ISP router)

Step-by-Step CLI for the L3 Switch
First, we must enable routing globally (which is off by default on Catalyst switches) and build our Switched Virtual Interfaces (SVIs).

! Enable Layer 3 Routing
ip routing

! Create the VLANs
vlan 10
 name Corporate
vlan 20
 name Guest
exit

! Configure Inter-VLAN Routing Gateways
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown

! Configure the Link to the simulated Internet
interface GigabitEthernet1/0/1
 no switchport
 ip address 203.0.113.1 255.255.255.252
 no shutdown

! Default route out to the Internet
ip route 0.0.0.0 0.0.0.0 203.0.113.2

2. Writing the Intent (The Extended ACL)
We want Guests to reach the Internet, but never the Corporate subnet. We apply this ACL Inbound on the Guest SVI (Vlan 20) so the L3 switch drops the traffic the absolute moment it arrives, before wasting processing power routing it.

ip access-list extended GUEST_RESTRICTION
 ! 1. Deny access to the Corporate subnet
 deny ip 192.168.20.0 255.255.255.0 192.168.10.0 255.255.255.0
 
 ! 2. Permit everything else (The Internet)
 permit ip any any
exit

! Apply the intent to the interface
interface vlan 20
 ip vlan inbound
 ip access-group GUEST_RESTRICTION in

 3. Real-Time Debugging & Verification
When you run into that classic "silent failure" where a port flips its operational mode, these are your primary real-time validation tools in Packet Tracer.

Checking the Trunk
If inter-VLAN traffic stops moving entirely, run this to see if your trunk links are actually trunking:

show interfaces trunk

If your link isn't listed here, it has reverted to access mode. To hard-code it so it cannot silently flip or negotiate down, use:

interface GigabitEthernet1/0/2
 switchport mode trunk
 switchport nonegotiate

 Verifying the Simulation Cases
Switch Packet Tracer from Realtime to Simulation mode (bottom right corner) and use the Add Simple PDU (P) tool to track the envelopes step-by-step.

Case 1: Guest PC to Internet Server (203.0.113.2)

Result: Works. The switch checks the ACL, skips line 1 (no match), matches line 2 (permit ip any any), routes it out G1/0/1.

Case 2: Guest PC to Corporate PC

Result: Blocked. You will see the envelope travel up to the L3 Switch. The switch pulls the packet inside, evaluates the inbound ACL on Vlan 20, hits line 1 (deny ip...), and drops it. A red X appears on the envelope.

Case 3: Corporate PC pings Guest PC

Result: The Request succeeds, but the Reply fails!
Because the ACL is one-way (only applied inbound on Vlan 20), the Corporate ICMP Echo Request goes right through the switch to the Guest PC. The Guest PC receives it and generates an Echo Reply. But when that Reply hits the Vlan 20 SVI to go back? The ACL blocks it because the source is now Guest and the destination is Corporate.

4. The Brainteaser: Why the Different Forwarding Behaviors?
You observed something brilliant: when Corp-PC1 pings Guest-PC2, the packet is flooded to multiple ports on the Corporate Switch, but handled via unicast (exactly one device) on the Guest Switch.

Here is exactly why that happens:

The Corporate Switch Floods Because of a "CAM Table Miss"
When Corp-PC1 wants to send a packet to Guest-PC2, it discovers that the destination IP (192.168.20.X) is on a completely different subnet. Therefore, Corp-PC1 doesn't look for Guest-PC2's MAC address; it looks for its Gateway's MAC address (the L3 switch's Vlan 10 SVI).

If the Corporate Access Switch has dropped the Gateway's MAC from its Content Addressable Memory (CAM/MAC) table due to an aging timer timeout (typically 300 seconds), it experiences an Unknown Unicast. Because it doesn't know which port holds that MAC, it duplicates and floods the frame out of every single port in Vlan 10 to guarantee delivery.

The Guest Switch Delivers Direct Because of Dynamic ARP
Once the L3 switch receives the frame, it strips off the Layer 2 header and looks at the Layer 3 destination (192.168.20.X). To route it down to the Guest zone, the L3 switch must perform an Address Resolution Protocol (ARP) lookup to find Guest-PC2's MAC address.

The L3 Switch sends an ARP request down into VLAN 20.

Guest-PC2 replies directly to the L3 switch.

This process instantly populates the Guest Switch's MAC table with Guest-PC2's exact port assignment.

By the time the actual ping packet is forwarded down from the L3 switch into the Guest switch, the Guest switch knows exactly where Guest-PC2 lives. No flooding required—just crisp, targeted unicast delivery.
