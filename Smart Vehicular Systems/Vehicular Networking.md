
### Bus Systems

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