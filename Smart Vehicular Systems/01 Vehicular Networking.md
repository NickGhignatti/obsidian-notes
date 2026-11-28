
## Bus Systems

> [!NOTE] Bus Systems
> Digital communication network introduced to connect the ECU (Electronic Control Units)

Main characteristics:
- **Shared Medium** : all connected nodes share the same physical way to communicate, they receive all the traffics due to the broadcast nature and need some arbitration mechanisms to manage access.
- **Message oriented** : no usage of traditional destination addresses, only broadcast and multicast transmissions with message IDs.
- **Reliable Network Infrastructure** : traditional copper cables have been replaces with several control units. 

Main advantages:
- Less weight and costs due to the less material used to create a vechicle.
- More modularity.
- Shorter development cycle thanks to the reuse of components and the usage of standardized protocols and test plans.
#### Control and monitoring networks
They manage difficult activities like engine control, the security systems (AirBag, ESP), external sensors and X-by-Wire systems or they simplify the commands inside the system.
Main protocols are **CAN**, **LIN** and **FlexRay**.
#### Multimedia Bus
Mainly for data-intensive transmissions of data that should reach navigation controls, radio and connectivity, a typical example of bus is **MOST**.

Example of a multiple bus system:
![[Pasted image 20261024231641.png]]

### In-Car Networking
#### ISO/OSI Layers
Layered communication architecture, each layer has a function and each function has a protocol.
Each layer communicate only with the adjacent ones through interfaces that follow rigid specification.
![[Pasted image 20261102113858.png]]
each layer has its responsibilities:
- **Physical** layer: specifies mechanical, electrical properties to transmit bits, manage time synchronization, coding, modulation, etc
- **Data Link** layer: checked transmission of frames, frame synchronization, error checking, flow control, etc
- **Network** layer: transmission of datagrams / packets, connection setup, routing, resource management, etc
- **Transport** layer: reliable end-to-end transport of segments.
- **Session** layer: establish and tear down sessions.
- **Presentation** layer: define syntax and semantics of information.
- **Application** layer: communication between applications.

> [!tip] A bit of history
> First microprocessor in vehicle in 1980
> Communication via point to point connections
> Simple control lines, little real data transmissions
> True data transmission for connection external diagnosis equipment
> Birth of standard for character transmission, via K-Line (ISO 9141)
> Finally: introduction of data buses for in-vehicle communication
> Later standardized as CAN  (ISO 11898)
> Use in series production models starts 1991

Use cases:
- Drive-line $\rightarrow$ Engine and transmission control.
- Active Safety $\rightarrow$ Electronic Stability Program (ESP).
- Passive Safety $\rightarrow$ Air bag, belt tensioners.
- Comfort $\rightarrow$ Interior lighting, A/C automation.
- Multimedia & Telematics $\rightarrow$ Navigation system, CD changer.
#### Classification
- **On-Board communication**: it's used for complex control and monitoring task, simplification of wiring and for multimedia bus system.
- **Off-Board communication**: it's used for diagnosis, flashing and debugging.
![[Pasted image 20261116103658.png]]

Famous network topologies are:
- Line.
- Star.
- Ring.
For coupling elements in these topologies we have different tools, like:
- Repeater: signal amplification and signal refreshing.
- Bridge: medium/timing adoption and unfiltered forwarding.
- Router: filtered forwarding.
- Gateway: address adaptation, speed adaptation and protocol adaptation.
Possible medium:
![[Pasted image 20261116113438.png]]
And possible classification according to bus access:
![[Pasted image 20261116113538.png]]

- **Deterministic**:
	- *Centralized*: use a master/slave approach and they are used in a simple request/response pattern.
	- *Distributed*: they use token based protocol, TDMA protocols for example.
- **Random**:
	- *Non collision free*: CSMA/CA which is collision avoidance, CSMA/CD which is collision detection.
	- *Collision free*:.
Typical structure of an **ECU**:
![[Pasted image 20261116140840.png]]

# Part 01: In-CAR Networking

> [!NOTE] CAN
> Controller Area Network
## CAN
Born in 1986, used in bus network topology, composed by many (many) physical layers. It is common to have up to 110 nodes at 125 kb/s.
Based on two signal levels:
- *low* (dominant).
- *high* (recessive).
### CAN Bus
Is part of the ISO 11898, have two modalities:
- Low Speed CAN: 125 Kb/s.
- High Speed CAN: 1 Mb/s.
It specifies the layer 1 and 2 of the ISO/OSI, it is random access, collision free (CSMA/CR with bus arbitration) message oriented without destination address (implicit broadcast/multicast).

Physical layer:

|                         | Low Speed CAN                   | High Speed CAN      |
| ----------------------- | ------------------------------- | ------------------- |
| frequency               | 125 kBit/s                      | 500 kBit/s          |
| wiring                  | standard two wire line suffices | twisted pair wiring |
| max branch lines length | no restriction                  | max 30cm            |
| terminating resistors   | optional                        | mandated (120 Ohm)  |
| signal volt             | swing 5V                        | swing 2V            |
#### CSMA/CR with bitwise arbitration
Avoids collision by priority-controlled bus access.
Each message contains identifier corresponding to its priority.
Identifier encodes "0" dominant and "1" recessive: current transmission of "0" and "1" results in "0".
**Bit stuffing**: after 5 identical bits one inverted *stuff-bit* is inserted (ignored by receiver).
When no station is sending the bus reads "1" (recessive state).
Synchronization happens on bit level, by detecting start bit of sending station.
To close the communication the receiver wait for end of current transmission, basically for 6 consecutive recessive bits.

#### TTCAN (Time-Triggered CAN)
ISO 11898-4 extends CAN by TDMA functionality, it solves non-determinism of regular CAN (improving on mere 'smart' way of choosing message priority).
One node is a dedicated *"time master"* node, periodically sending reference messages starting *"basic cycles"*, even if the master fails the TTCAN keeps working cause there are up to 7 fallback nodes, chosen by arbitration which compete for transmission of reference messages.
Basic cycle consists of time slots, which can be exclusive (reserved for dedicated clients) or arbitration (regular CAN CSMA/CR with bus arbitration).
On a CAN bus the error detection is done both at low-level (through CRC detection) and high-level (through ACK messages).

## Smart Vehicular Systems
### From Function-Centric to Network-Centric vehicles
From isolated functions to networked intelligence (networking becomes a system enabler):
- Traditional model:
	- One function which implies one ECU.
	- Limited cross-domain communication. 
- Modern model:
	- Distributed functions.
	- Cross-domain data fusion.
	- Shared computation resources.
	- Software updates over network.

When bandwidth meets sensor fusion (**ADAS** Driver), ADAS changed everything:
- Camera: ten to hundreds of Mbps.
- Radar/Lidar: continuous high-rate data streams.
- Sensor fusion requires cross-domain communication.
- Centralized processing demands backbone bandwidth.
- Legacy bus systems were not designed for this.

Challenges of communication:
- Low latency.
- Jitter.
- Deterministic behaviour.
- Robustness against AGI.
- Low cost.
- Low weight.
- Fault tolerance and containment.

### Controlled Area Network (CAN): Design Philosophy
#### CAN Design Principles
- *Message oriented* communication.
- *Broadcast medium*.
- *No node addresses*.
- *Priority based arbitration*.
- *Collision-free access* (bitwise arbitration).
- Designed for robustness, real-time control and cost efficiency.
#### Real-Time Characteristics of CAN
- CSMA with bitwise arbitration.
- *Non-preemptive* priority scheme.
- Highest priority message wins.
- *Bounded latency* for critical messages.

There are architectural scaling limits of legacy bus systems:
- <= 1 Mbps bandwidth.
- Shared medium.
- Increasing arbitration delay under load.
- Limited payload size.
- No native IP support.
- The **scaling problem**:
	- Legacy architecture assume:
		- Functional domains are isolated.
		- Limited cross-domain traffic.
		- Distributed processing.
	- Modern vehicles require:
		- Sensor fusion.
		- Centralized AI processing.
		- OTA updates.
		- Cross-domain data exchange.

Legacy bus systems were optimized for control, not optimizations.
#### Control network vs Data network paradigm
- *Control network*:
	- Small payloads.
	- Periodic signals.
	- Local loops.
	- Deterministic arbitration.
- *Data network*:
	- Large payloads.
	- Event driven streams.
	- Multicast/IP.
	- Central compute.

Automotive is shifting from control-centric to data-centric.
#### Shared medium vs Switched medium
![[Pasted image 20261123121341.png]]
- **Shared medium** (*BUS* based):
	- All nodes see all traffic.
	- Arbitration required.
	- Load-dependent latency.
	- Broadcast by design.
- **Switched medium** (*Point-to-Point* links):
	- Dedicated links between nodes.
	- No collisions.
	- Isolated traffic per link.
	- Scalable bandwidth.

#### Fault containment and scalability
##### How topology affects failure propagation
- Shared BUS: 
	- Electrical faults can affect entire network.
	- Traffic overload impacts all nodes.
- Switched network:
	- Link-level isolation.
	- Fault containment per segment.
	- Traffic shaping possible.
- Scalability:
	- Bus: bounded by arbitration.
	- Switched: bounded by switch capability.
##### Architecture defines what the vehicle can do
Topology influences: 
- Maximum data throughput.
- Determinism guarantees.
- Cross-domain communication.
- Safety mechanism.
- Software updates capability.

#### The ADAS (Advanced Driver Assistance System) revolution
- Camera-based perception.
- Radar-based environment sensing.
- Lidar (in higher automation levels).
- Sensor fusion across domains.
- AI-based decision systems.

There is a sensor data explosion:
![[Pasted image 20261123140534.png]]
Bandwidth scales linearly with sensors, fusion scales non-linearly.
##### From domain separation to cross-domain fusion
**Traditional domain architecture**:
- Powertrain domain.
- Body domain.
- Infotainment domain.
- Safety domain.
- Limited interaction between domains.

ADAS requires:
- Cross-domain sensor sharing.
- Shared processing resources.
- Centralized data aggregation.
- Real-time coordination.
- Domains are no longer isolated.
##### The compute shift: from distributed to centralized
**Legacy model**:
- Many small ECUs.
- Each performs a dedicated function.
- Network used for coordination.

**Emerging model**:
- High-performance compute units (HPC).
- Centralized AI processing.
- Zonal controllers for aggregation.
- Ethernet backbone.

Processing becomes centralized, the network become critical infrastructure.
Physical constraints:
- Copper wiring adds weight.
- Weight impact efficiency.
- Wiring complexity increase failure points.
- Maintenance complexity grows.

More sensors should not mean more wires, architecture must reduce physical complexity.
##### Control-centric vs Data-centric vehicle: the architectural tension
**Control-Centric Architecture**:
- Small periodic messages Distributed. 
- ECUs (one function → one unit). 
- Hard real-time determinism. 
- Local feedback control loops.
- Tight hardware–software coupling. 
- Optimized for: Stable, safety-critical control systems.
**Data-Centric Architecture**:
- Large continuous data streams.
- Centralized high-performance compute. 
- Event-driven processing.
- Service-oriented communication. 
- Decoupled software components. 
- Optimized for: Perception, AI, OTA, cross-domain intelligence.

- The Tension Modern vehicles require both: 
	- Hard real-time control.
	- High-throughput data processing.
- Networking must support both paradigms simultaneously.

Ethernet becomes a necessity, and this leads to *[[02 In-Car Networking#^700f30|automotive ethernet]]*. It became an IP-native infrastructure, thanks to the advantages like native support for IPv4/IPv6, the multicast support, a standard routing mechanism and the integration with off-board communication; it enables over-the-air updates (*OTA*), cloud integration, fleet management and remote diagnostic.

##### Service-Oriented Communication in vehicles
*Signal based*:
- Periodic messages.
- Pre-defined identifiers.
- Tight coupling.

*Service based*:
- *Dynamic service discovery*.
- *Request/Response* model.
- *Event-driven* communication.
- Software *components* decoupled.

![[Pasted image 20261123145100.png]]
Ethernet enabled the **zonal architecture**.
#### Zonal Architecture
The vehicle is divided logically into zones:
- Front-left.
- Front-right.
- Rear-left.
- Rear-right.
- Center.

Each zone aggregates sensors and actuators and is connected via high-speed backbone.
The networking becomes hierarchical.
![[Pasted image 20261123145637.png]]
##### High Performance Central Compute
- AI acceleration (*GNU/NPU*).
- Sensor fusion.
- Decision logic.
- Software updates.
- Cybersecurity management.
- Edge ECUs becomes I/O concentrators and smart gateways.
- Compute shifts from distributed to centralized.

##### Networking in Zonal + Centralized architecture
It must provide:
- *High throughput*.
- *Deterministic latency*.
- *Traffic isolation*.
- *Multicast efficiency*.
- *Redundancy*.
- *Time synchronization*.

All this leads to *automotive ethernet* + **TSN**.
##### Wiring reduction and physical optimization
From *harness explosion* to *structured backbone*:
- Distributed architecture: 
	- Long signal paths.
	- Heavy harness.
	- Complex routing.
- Zonal architecture:
	- Short local connections.
	- Structured backbone.
	- Reduced weight.
	- Improved maintainability.

Networking impact mechanical design.
#### Software-Defined Vehicle (SDV) concept

> [!TIP] Software Defined Vehicle
> Main characteristics are:
> - Decoupled hardware and software.
> - Centralized compute.
> - Service oriented architecture.
> - OTA updates.
> - Continuous feature deployment.
> - Cloud integration.
> 
> Requires:
> - IP-native, scalable, deterministic network infrastructure.

#### Architecture Evolution Summary
- Distributed ECUs + bus systems.
- Domain controllers + mixed buses.
- Zonal controller + ethernet backbone.
- Centralized compute + SDV

---

> [!NOTE] Key Takeaways
> - The shift is not about speed, it is about architecture.
> - Legacy buses were optimized for control, modern vehicles require data-cetric computation.
> - Architecture now determines:
> 	- Scalability.
> 	- Safety.
> 	- AI capability.
> 	- Evolution.
> - Which raises a fundamental question: can ethernet provide deterministic guarantees?

