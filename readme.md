# RISC-V Microcontroller Computing Cluster

A distributed embedded computing system built around 24 RISC-V microcontroller-based worker nodes coordinated by a central controller.

The project involved system architecture development, 4-layer PCB design and routing, embedded firmware development, inter-node communication, and implementation of a custom bootloader for centralized firmware updates.

A functional hardware prototype was assembled as part of the development.

## 1. System Architecture

The system consists of a central controller and 24 independent computing nodes connected through a shared I²C bus.

### Block Diagram

```mermaid
flowchart TB
    HOST["External Host"]
    
    subgraph CLUSTER["Computing Cluster"]
        MASTER["Central Controller<br/>CH32V307RCT6<br/>RV32IMAC · 144 MHz"]
        BUS(("I²C Bus<br/>100 kHz"))
        
        subgraph NODES["Computing Nodes"]
            N1["CH32V003<br/>48 MHz"]
            N2["CH32V003<br/>48 MHz"]
            N3["CH32V003<br/>48 MHz"]
            N4["..."]
            N5["CH32V003<br/>48 MHz"]
        end
        
        MASTER <--> BUS
        BUS <--> N1
        BUS <--> N2
        BUS <--> N3
        BUS <--> N4
        BUS <--> N5
    end
    
    HOST <-->|Ethernet / TCP| MASTER
```

### Hardware Configuration

| Component | Microcontroller | Architecture | Clock | Flash | SRAM |
|---|---|---|---:|---:|---:|
| Central Controller | CH32V307RCT6 | RV32IMAC | 144 MHz | 256 KB | 64 KB |
| Computing Nodes ×24 | CH32V003F4P6 | RV32EC | 48 MHz | 16 KB | 2 KB |

**Communication interfaces:**
- Ethernet — external network communication.
- I²C — communication between the central controller and computing nodes.
- UART — debugging and diagnostic output.
- WCH-Link — hardware programming and debugging.

## 2. Embedded Firmware Development

Developed embedded C firmware for both microcontroller platforms, implementing centralized cluster management and communication between the controller and worker nodes.

### Central Controller — CH32V307RCT6

Implemented the firmware responsible for network communication, node management, and coordination of the computing cluster.

**Network communication:**
- Ethernet initialization using the integrated Ethernet controller and WCHNET stack.
- Automatic network configuration via DHCP.
- TCP socket initialization and management.
- Network event handling and connection monitoring.
- Ethernet interface status monitoring.

**Inter-node communication:**
- I²C master implementation operating at 100 kHz.
- Automatic I²C bus scanning and connected-node discovery.
- Register-based communication protocol.
- Command transmission and worker-node status monitoring.
- Periodic communication with connected nodes.
- Transmission retries, timeouts, and error handling.
- I²C bus recovery procedure.

**System management:**
- Hardware peripheral and clock initialization.
- Timer configuration and interrupt handling.
- UART diagnostic logging.
- Network and communication state monitoring.

### Computing Nodes — CH32V003F4P6

Developed firmware for individual worker nodes operating as I²C slaves.

**Communication implementation:**
- I²C slave interface implementation.
- Interrupt-driven communication handling in the application firmware.
- Register-based command and data exchange.
- Finite state machine for processing I²C communication events.
- Command processing and node status management.
- Device identification and firmware version registers.

**Application firmware:**
- Peripheral control and LED status indication.
- Command execution and status reporting.
- Controlled transitions between application firmware and bootloader.
- Separation of bootloader and application functionality in Flash memory.

## 3. Custom Bootloader Development

Designed and implemented a custom bootloader for the CH32V003 computing nodes, enabling centralized firmware updates through the master controller.

The bootloader eliminates the need for direct external programmer access to each individual microcontroller during firmware deployment.

### Bootloader Architecture

```mermaid
flowchart TD
    IMAGE["Firmware Image"]
    MASTER["Central Controller<br/>CH32V307"]
    PACKET["64-byte Firmware Pages<br/>Page Address + CRC16"]
    I2C["I²C Communication"]
    BL["Worker Node Bootloader<br/>CH32V003"]
    CHECK{"CRC16 Validation"}
    FLASH["Flash Page Erase<br/>& Programming"]
    ERROR["Update Error Status"]
    STATUS["Update Status Reporting"]
    APP["Application Firmware"]

    IMAGE --> MASTER
    MASTER --> PACKET
    PACKET --> I2C
    I2C --> BL
    BL --> CHECK
    CHECK -->|Valid| FLASH
    CHECK -->|Invalid| ERROR
    FLASH --> STATUS
    STATUS -->|Update Complete| APP
```

### Bootloader Implementation

- Developed a dedicated bootloader firmware for the CH32V003.
- Implemented an I²C slave interface for receiving update commands and firmware data.
- Designed a register-based bootloader communication protocol.
- Implemented page-based Flash memory programming using 64-byte data blocks.
- Developed low-level Flash page erase and programming routines.
- Implemented CRC16 validation to verify firmware integrity before programming.
- Added update-state reporting and error handling.
- Implemented controlled transfer of execution to application firmware after updating.
- Implemented application startup and bootloader transition mechanisms.

### Firmware Update Protocol

The bootloader uses a register-based command interface.

| Command | Function |
|---|---|
| `CMD_START_UPDATE` | Initialize firmware update mode |
| `CMD_WRITE_PAGE` | Validate and program a Flash page |
| `CMD_JUMP_TO_APP` | Transfer execution to application firmware |

**Update sequence:**

1. The central controller initiates the update procedure.
2. Firmware data is divided into 64-byte pages.
3. Each page is transmitted over I²C with its address and CRC16 checksum.
4. The worker bootloader validates the received data.
5. The corresponding Flash page is erased and programmed.
6. The bootloader reports the update status.
7. After successful programming, execution is transferred to the application firmware.

This approach provides a centralized firmware deployment mechanism for the distributed MCU architecture.

## 4. PCB Design & Routing

Designed the hardware implementation of the computing cluster, from electrical schematics to 4-layer PCB layout and routing.

### PCB Design

- Electrical schematic development for the complete system.
- Component selection and hardware interface integration.
- 4-layer PCB stackup design.
- Component placement and PCB routing.
- Integration of 25 RISC-V microcontrollers on a single PCB.
- Routing of the shared I²C communication bus between the central controller and worker nodes.
- Integration of Ethernet and USB-to-UART interfaces.
- Implementation of programming and debugging connectors.
- Design of clock and reset circuits.
- Decoupling and I²C pull-up circuit implementation.
- Individual LED indication circuits for worker-node diagnostics.

### Hardware Functional Blocks

The PCB integrates the following functional sections:

- Central processing and network management unit.
- Distributed computing nodes.
- Inter-controller communication interface.
- Ethernet communication interface.
- Programming and debugging interfaces.
- Hardware status indication.

## 5. Hardware Implementation & Prototyping

The design was brought beyond the schematic and PCB layout stage to a functional hardware prototype.

**Hardware integration activities:**
- PCB assembly and component integration.
- Microcontroller programming and firmware deployment.
- Hardware bring-up of the central controller and computing nodes.
- Initialization and verification of I²C communication.
- Ethernet interface initialization.
- Verification of node detection and status indication.
- Hardware and firmware debugging during prototype integration.

## 6. Hardware Diagnostics & Reliability

Implemented hardware-level and firmware-level mechanisms for monitoring and diagnosing the distributed system.

**Diagnostic features:**
- Individual visual status indication for all computing nodes.
- Automatic I²C device discovery.
- Monitoring of communication errors and unresponsive nodes.
- I²C transmission retry mechanisms and timeouts.
- Bus recovery procedure.
- Worker-node reset support.
- UART diagnostic output for central controller debugging.

The implemented mechanisms simplify identification of communication failures and individual node malfunctions.

## Technical Summary

| Area | Technologies / Components |
|---|---|
| MCU Architecture | RISC-V RV32IMAC, RV32EC |
| Central MCU | WCH CH32V307RCT6 |
| Worker MCU | WCH CH32V003F4P6 |
| Firmware | Embedded C |
| Networking | Ethernet, TCP, DHCP |
| Inter-node Communication | I²C |
| Firmware Integrity | CRC16 |
| Bootloader | Custom I²C Bootloader |
| Flash Programming | Page-based, 64-byte blocks |
| Debugging | UART, WCH-Link |
| PCB Design | 4-layer PCB, schematic design, component placement, routing |
| Hardware | Functional prototype |

## My Engineering Contribution

- System-level hardware architecture design.
- Electronic schematic development and 4-layer PCB design.
- Component selection, placement, and routing.
- Embedded C firmware development for central and worker MCUs.
- I²C communication protocol implementation.
- Custom bootloader architecture and implementation.
- Low-level Flash memory programming and firmware integrity verification.
- Hardware assembly, integration, and bring-up.
- Hardware and firmware debugging.