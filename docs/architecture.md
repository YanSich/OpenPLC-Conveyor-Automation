# System Architecture

## 1. Overview

The system implements a simulated industrial conveyor belt controller using OpenPLC and IEC 61131-3 Ladder Logic.

The development and execution environments are hosted within an Ubuntu virtual machine. The OpenPLC Editor provides the programming interface, while a containerized OpenPLC Runtime executes the controller logic.

No physical industrial equipment is connected to the system.

## 2. Environment Specifications

| Component | Specification |
|---|---|
| Physical host | Windows workstation |
| Hypervisor | VMware Workstation |
| Guest operating system | Ubuntu Linux |
| Container platform | Docker |
| PLC development environment | OpenPLC Editor v4.3.4 |
| PLC execution environment | OpenPLC Runtime v4.3.2 |
| Programming language | Ladder Logic (LD) |
| Runtime container | openplc-runtime |
| Runtime address | 127.0.0.1 |
| Published runtime port | TCP 8443 |
| Configured task interval | 20 ms |

## 3. Logical Architecture

```mermaid
flowchart TD
    A[Windows Physical Host] --> B[VMware Workstation]
    B --> C[Ubuntu Virtual Machine]

    C --> D[OpenPLC Editor]
    C --> E[Docker Engine]

    E --> F[OpenPLC Runtime v4]
    D <-->|Local communication| F

    F --> G[PLC Control Logic]
    G <--> H[Simulated Inputs and Outputs]
    G <--> I[Persistent Fault Storage]
```

The architecture separates program development from program execution.

The Editor is responsible for creating, configuring, compiling, and deploying the controller. The Runtime is responsible for executing the deployed program.

The Runtime can continue executing the controller independently of the Editor.

## 4. Component Responsibilities

### 4.1 Physical Host and Virtualization

The Windows workstation provides the physical computing resources.

VMware Workstation hosts the Ubuntu virtual machine, providing a dedicated environment for industrial automation development and experimentation.

### 4.2 OpenPLC Editor

The Editor provides the following functionality:

- Graphical Ladder Logic development.
- Variable declaration and configuration.
- Program compilation.
- Runtime deployment.
- Controller execution management.
- Live variable monitoring.
- Debugger-based input simulation.

### 4.3 Docker

Docker provides the containerized environment in which the OpenPLC Runtime operates.

Containerization separates the Runtime application and its dependencies from the broader guest operating system.

### 4.4 OpenPLC Runtime

The Runtime executes the deployed PLC program and maintains its operational state.

Its responsibilities include:

- Cyclic program execution.
- Input and output processing.
- Internal variable management.
- Function block execution.
- Persistent storage of retained variables.
- Communication with the Editor.

## 5. Controller Execution Model

The controller is configured with the following task parameters:

| Parameter | Value |
|---|---|
| Task name | task0 |
| Triggering method | Cyclic |
| Task interval | 20 ms |
| Task priority | 1 |
| Program instance | instance0 |
| Program name | main |

The configured task interval corresponds to a nominal execution frequency of 50 cycles per second.

During cyclic execution, the controller evaluates its Ladder Logic, updates internal states, and determines the required output states.

The configured interval represents the intended scheduling behavior. Actual execution timing and scheduling jitter were not measured.

## 6. Input and Output Architecture

### 6.1 Simulated Digital Inputs

| Variable | Function | Active state |
|---|---|---|
| START_BUTTON | Motor activation request | TRUE |
| STOP_BUTTON | Stop circuit status | FALSE indicates stop request or simulated signal interruption |
| FAULT_DETECTED | External fault indication | TRUE |
| RESET_BUTTON | Manual fault reset request | TRUE |

### 6.2 Simulated Digital Outputs

| Variable | Function |
|---|---|
| MOTOR | Conveyor motor control command |
| FAULT_LIGHT | Fault warning indication |

### 6.3 Functional Signal Flow

```mermaid
flowchart LR
    A[Start Button] --> E[PLC Control Logic]
    B[Stop Button] --> E
    C[Fault Signal] --> E
    D[Reset Button] --> E

    E --> F[Motor Command]
    E --> G[Fault Warning Light]
    E <--> H[Retained Fault State]
```

The inputs and outputs are simulated Boolean variables. No physical pin assignments or external hardware interfaces are configured.

Input conditions are manipulated through the OpenPLC debugger during functional testing.

## 7. Persistent Storage

The controller uses persistent storage to preserve the latched fault state across tested restart conditions.

| Parameter | Configuration |
|---|---|
| Retained variable | FAULT_LATCHED |
| Declaration attribute | RETAIN |
| Persistent storage | Enabled |
| Storage location | Runtime default |
| Save interval | 5 seconds |

The retained fault state prevents a normal controller restart from automatically clearing a previously stored fault condition.

Other operational variables, including the motor command and startup readiness flags, are not configured for retention.

![Persistent storage configuration](../images/03-persistent-storage.png)

Periodic storage introduces a potential interval during which a newly changed fault state may not yet have been written to persistent storage.

Unexpected power loss before a storage operation was not validated.

## 8. Communication Architecture

The OpenPLC Editor communicates with the Runtime using the local loopback address, 127.0.0.1.

The Docker Runtime service is published on TCP port 8443 and bound to the loopback interface.

Observed Editor communication includes REST-based control operations and a WebSocket-based debugging channel.

No external SCADA system, HMI, fieldbus network, or industrial communication protocol is configured as part of this project.

## 9. Native Project Structure

The OpenPLC source files are preserved within the repository's src directory.

```text
src/
├── project.json
├── datatypes/
├── devices/
│   ├── configuration.json
│   ├── pin-mapping.json
│   ├── servers/
│   └── remote/
└── pous/
    ├── functions/
    ├── function-blocks/
    └── programs/
        └── main.ld
```

| File | Responsibility |
|---|---|
| project.json | Project metadata, task configuration and debugger variable selection |
| configuration.json | Runtime target and persistent storage configuration |
| pin-mapping.json | Physical input and output mapping |
| main.ld | Variable declarations and graphical Ladder Logic representation |

Generated compilation artifacts are excluded from version control.

## 10. Architecture Limitations

The architecture represents a software-based industrial automation laboratory rather than a production industrial control system.

It does not implement:

- Physical motor control.
- Electrical protection circuits.
- Safety-rated emergency stop systems.
- Physical sensor feedback.
- Industrial network segmentation.
- Redundant controllers.
- Safety-certified fault management.

The environment is intended exclusively for educational development, experimentation, and functional software validation.
