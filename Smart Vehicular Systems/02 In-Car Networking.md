### In-Car Ethernet
Main types:
- *One Pair Ether-Net* (**OPEN**): manufactured by alliance SIG in 2014, Broadcom, 100 Mbit/s on single twisted pair, un-shielded. Provide power over ethernet.
- *Reduced Twisted Pair Gigabit Ethernet* (**RTPGE**) task force: 1 Gbit/s over up to 15m in a single twisted pair cable.

### Automotive Ethernet ^700f30

Authomotive ethernet is a system level shift, it represents a structural transformation of the EE architecture, impacting:
- Software organization.
- Network topology.
- Update strategy.
- Domain separation.
- Scalability.

Automotive is a full-stack technology, it covers all the ISO/OSI levels, it reuse IT protocols (i.e. IP, TCP/UDP, VLAN, TLS), uses layer decoupling to improve architectural flexibility.
![[Pasted image 20261125164032.png]]
>[!tip] The trigger
>The original trigger for a switch from a central gateway + CAN architecture was the fact that there was a software update bottleneck (timing to download several gigas was huge) 

### Communication systems
#### Classification according to medium access
- Master-Slave.
- TDMA.
- **CSMA/CD**.
  Carrier Sense Multiple Access with Collision Detection:
	- sense carrier.
	- if idle transmits.
	- if collision detected abort.
	- exponential backoff.
- Deterministic vs Probabilistic access.
- Bus arbitration vs carrier sensing.

The concept of a shared medium:
- *Multiple nodes share* some physical medium.
- *Arbitration* is required.
- Possibility of *collisions*.

##### Collision domains and propagation delay
Collision detection requires:
- Signal transmission time < Frame transmission time
- Minimum frame size constraint (64 bytes)
- Network diameter limitations

This is fundamental in classic ethernet design, this drive a transition to switched ethernet, which introduce:
- Dedicated Point-to-Point links.
- Elimination of shared medium.
- Separate collision domains per spot.

Automotive ethernet uses:
- Full-duplex connection.
- No collisions possible.
- CSMA/CD disabled.

This imply that ethernet MAC behave differently in switched networks.
##### Switching
###### Store-and-Forward Switching
Switch operation:
- Receive full time.
- Check CRC.
- Forward to destination port.
Implications: 
- Per-hop latency.
- Buffering.
- Deterministic per-hop delay.

Cut-through switching (conceptual):
- Trade-off latency vs robustness
- It is an alternative switching mode:
	- Forward after reading destination MAC.
	- Lower latency.
	- Less error checking.

MAC learning and forwarding: 
- Switch maintains:
	- MAC address table
	- port mapping
	- Flooding if unknown destination

There are architectural implications, like the *traffic becomes selective* and not broadcast-dominated.
Switches *remove collision* but:
- Queues can build up
- Head-of-line blocking
- Competing traffic classes

This is the motivation of **TSN**.

###### Bus vs Switch
![[Pasted image 20261127151805.png]]
##### Architectural implication
- Bus architecture follows a *global arbitration logic*.
- Switched architecture follows a *distributed forwarding logic*, *localized contention* and *traffic engineering possible*.
Switch become **architectural primitives**.
### PHY Landscape
![[Pasted image 20261127153723.png]]
Automotive ethernet contraints:
- 15m channel
- 25m for 10BASE-T1S optional
- Point-to-Point (T1)
- Multidrop (T1S)
