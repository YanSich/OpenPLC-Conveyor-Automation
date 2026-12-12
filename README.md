# Conveyor Belt Automation

**PLC Programming | Industrial Control Logic | Fault Management**

## Project Overview

I developed this project to gain practical experience in industrial automation, PLC programming, and Operational Technology (OT).

The project simulates an industrial conveyor belt controlled by a Programmable Logic Controller (PLC), using OpenPLC and IEC 61131-3 Ladder Logic.

Starting with a basic Start/Stop controller, I progressively expanded the system to incorporate motor latching, startup protection, fault detection, persistent fault storage, and controlled recovery procedures.

The objective was not simply to create a functioning controller, but to understand its underlying logic, investigate unexpected behavior, and validate its operation through structured testing.

## Safety Disclaimer
This project is intended exclusively for educational purposes and software-based industrial automation simulation.
The controller has not been validated against physical industrial equipment, assessed for compliance with industrial safety standards, or certified for safety-critical applications.

DO NOT deploy this controller in production environments or use it to operate physical machinery without independent engineering review, appropriate safety mechanisms, risk assessment, and comprehensive validation.

The software is provided without warranty, subject to the terms of the MIT License.

## Development Transparency - AI 
This project was completed as a hands-on learning exercise with AI assisted technical guidance, design discussions, and documentation.

Implementation, environment configuration, testing, and practical troubleshooting were performed by me.

## Key Features

- Start/Stop motor control with seal-in logic.
- Stop command priority over Start commands.
- Rising-edge detection using R_TRIG function blocks.
- Protection against unintended startup and automatic restart.
- Fault detection and fault latching.
- Dedicated fault warning indication.
- Manual fault reset and controlled recovery.
- Persistent fault storage across tested controller restarts.
- Protection against held Reset commands during initialization.
- Structured functional and regression testing.

## Technologies Used

| Technology | Purpose |
|---|---|
| OpenPLC Editor v4.3.4 | PLC program development |
| OpenPLC Runtime v4.3.2 | Controller execution |
| IEC 61131-3 Ladder Logic | Industrial control programming |
| Docker | Containerized runtime environment |
| Ubuntu Linux | Development environment |
| VMware Workstation | Virtualization |
| Git & GitHub | Version control and project publication |

## System Architecture

The development environment consists of an Ubuntu virtual machine hosting both the OpenPLC Editor and a Docker-based OpenPLC Runtime.

The Editor communicates with the Runtime locally, allowing the controller to be compiled, deployed, monitored, and tested without physical industrial hardware.

The PLC program is configured with a cyclic task interval of 20 milliseconds.

## Controller Implementation

The final controller consists of:

- 8 Ladder Logic rungs.
- 4 input variables.
- 2 output variables.
- 5 internal Boolean variables.
- 2 rising-edge detection function block instances.
- 1 retained fault variable, included among the internal Boolean variables.

### Ladder Logic — Rungs 1–4

![Start edge detection, fault detection, reset edge detection and fault reset](images/01-ladder-logic-rungs-1-4.png)

### Ladder Logic — Rungs 5–8

![Motor control, startup protection, fault indication and reset startup protection](images/01-ladder-logic-rungs-5-8.png)

## Operational Behavior

### Normal Operation

A deliberate Start command activates the motor output. The motor remains active after the Start button is released through seal-in logic.

![Normal motor operation](images/04-normal-operation.png)

### Fault Handling

When a fault is detected, the controller deactivates the motor output and activates the fault warning indication.

Removing the triggering fault does not automatically clear the fault latch. A deliberate Reset command is required before normal operation can resume.

![Latched fault after removal of the triggering condition](images/05-fault-latched.png)

## Troubleshooting and Engineering Challenges

One of the most significant challenges encountered during development involved fault persistence across controller restarts.

Although the fault variable was declared with the RETAIN attribute, its value initially returned to its configured initial state following a restart.

Through independent investigation and troubleshooting, I identified that persistent storage also needed to be enabled in the OpenPLC device configuration.

After enabling persistent storage and repeating the experiments, the fault state was successfully preserved across the tested restart scenarios.

This demonstrated the importance of understanding both application logic and the underlying runtime configuration.

## Testing and Validation

The controller was evaluated through structured functional testing, including:

- Normal Start/Stop operation.
- Motor latching.
- Stop command priority.
- Simulated interruption of the Stop signal.
- Controller restart behavior.
- Fault detection and motor inhibition.
- Fault reset restrictions.
- Persistent fault storage.
- Startup protection.
- Regression testing following controller modifications.

A separate publication copy of the OpenPLC project was also successfully opened and compiled in the existing development environment.

Detailed test results and validation limitations are provided in the supplementary documentation.

## Repository Structure

| Directory | Contents |
|---|---|
| `src/` | Native OpenPLC project and configuration files |
| `images/` | Implementation and testing screenshots |
| `docs/` | Technical documentation |
| `tests/` | Test results and known limitations |

## Technical Documentation

- [System Architecture](docs/architecture.md)
- [Control Logic](docs/control-logic.md)
- [Deployment Guide](docs/deployment.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Test Results](tests/test-results.md)
- [Known Limitations](tests/known-limitations.md)

## Skills Developed

- PLC programming and Ladder Logic.
- Industrial control system fundamentals.
- Boolean logic and state management.
- Rising-edge detection.
- Fault handling and recovery logic.
- Linux and Docker environment management.
- Systematic troubleshooting.
- Functional testing and regression testing.
- Technical documentation and version control.

## Project Scope and Limitations

This project was developed as an educational industrial automation simulation.

No physical conveyor belt, motor, industrial sensors, or safety-rated hardware were connected. The motor output represents a simulated control command rather than verified physical motor operation.

The controller is not safety-certified and is not intended for deployment in production industrial environments.

---

**Author:** Yan Sichov  
**Completed:** December 2026  
**Project Category:** Industrial Automation / OT / ICS
