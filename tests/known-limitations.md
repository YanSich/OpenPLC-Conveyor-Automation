# Known Limitations

## 1. Overview

The conveyor belt controller was developed as an introductory industrial automation engineering project within a simulated environment.

Although the controller successfully demonstrated the expected behavior under tested conditions, several technical and operational limitations remain.

This document defines the boundaries of the implementation and its validation.

## 2. Hardware and Physical Environment

The controller operates entirely within a software-based simulation.

The following components were not implemented:

- Physical conveyor belt.
- Electric motor and motor starter.
- Physical pushbuttons and sensors.
- Electrical protection circuits.
- Physical input and output modules.
- Motor speed and position feedback.

The MOTOR variable represents a control command rather than confirmation that a physical motor is operating.

Mechanical failures, electrical interference, sensor failures, and physical equipment response times were not evaluated.

## 3. Industrial Safety

The implemented Stop circuit behavior, startup protection, and fault interlocks are software-based operational control mechanisms.

The controller does not implement:

- Safety-rated emergency stop circuits.
- Safety-certified PLC functionality.
- Redundant safety mechanisms.
- Physical energy isolation.
- Lockout/Tagout (LOTO).
- Authenticated maintenance authorization.

The manual Reset function does not verify the identity or authorization of the operator.

The controller has not undergone formal industrial safety assessment or certification and must not be used directly to control physical industrial equipment.

## 4. Persistent Storage

The FAULT_LATCHED variable is retained using the Runtime's persistent storage functionality.

The configured storage interval is five seconds.

Although retention was successfully demonstrated under tested restart conditions, the following scenarios remain unverified:

- Unexpected power loss.
- Interruption before completion of a storage operation.
- Persistent storage corruption.
- Storage device failure.
- Docker container deletion and recreation.

A newly detected fault may not have been written to persistent storage before an unexpected interruption.

Persistent storage must not be considered a substitute for independent industrial safety mechanisms.

## 5. Startup Protection

Held-input startup protection was evaluated using temporary project configurations with modified initial variable values.

These experiments demonstrated the expected settled controller behavior under controlled software initialization conditions.

However, the following conditions were not independently validated:

- Physical input continuity during power restoration.
- First-scan output transients.
- Input changes occurring during controller initialization.
- Hardware-dependent startup behavior.

Debugger forces could not reliably reproduce continuously held inputs across controller restarts.

## 6. Execution Timing

The controller is configured with a cyclic task interval of 20 milliseconds.

Actual execution timing was not measured.

The following characteristics remain unverified:

- Scan cycle consistency.
- Scheduling jitter.
- Maximum execution latency.
- Response time under increased system load.
- Deterministic real-time behavior.

The configured task interval must not be interpreted as a guaranteed physical equipment response time.

## 7. Industrial Communication and Cybersecurity

The project focuses on PLC programming and operational control logic rather than industrial cybersecurity.

Runtime communication is restricted to the local loopback interface within the Ubuntu environment.

The following capabilities were not implemented or assessed:

- Modbus or other industrial communication protocols.
- SCADA and HMI integration.
- Industrial network segmentation.
- Role-based operator access.
- Security monitoring and centralized logging.
- Industrial intrusion detection.
- Runtime vulnerability assessment.
- Adversarial testing.

The controller has not been evaluated against malicious input manipulation, unauthorized configuration changes, or compromised Runtime environments.

## 8. Development Environment

The OpenPLC Editor encountered a Chromium sandbox initialization issue within the original Ubuntu environment.

A temporary launch workaround using the --no-sandbox argument was implemented.

This workaround reduces application security protections and is not considered a permanent resolution.

Additionally, the original Docker image was obtained using the mutable latest tag rather than a recorded immutable image digest.

The publication copy was successfully compiled within the original development environment, but complete reconstruction and deployment within a newly created environment remain unverified.

## 9. Testing Limitations

Testing was performed manually using the OpenPLC debugger.

The project does not include:

- Automated functional testing.
- Automated regression testing.
- Continuous integration pipelines.
- Long-duration reliability testing.
- Exhaustive input combination testing.
- Hardware-in-the-loop testing.

Successful test results apply to the documented scenarios and do not establish correctness under every possible operating condition.

## 10. Potential Future Improvements

The following developments could extend the project beyond its current scope:

| Improvement | Objective |
|---|---|
| Physical hardware integration | Validate actual electrical and mechanical behavior |
| HMI integration | Provide an operator interface |
| Modbus TCP integration | Introduce industrial network communication |
| Additional sensor inputs | Expand process monitoring capabilities |
| Motor feedback | Distinguish commanded operation from actual operation |
| Automated testing | Improve repeatability and regression coverage |
| Execution timing analysis | Evaluate controller performance |
| Industrial network segmentation | Introduce OT network security principles |
| Security monitoring | Investigate industrial network and controller activity |
| Runtime version pinning | Improve deployment reproducibility |

These improvements represent potential future development directions and are not part of the current implementation.

## 11. Conclusion

The project demonstrates foundational PLC programming, Ladder Logic development, motor control, fault management, persistent storage, and functional testing.

Its scope is intentionally limited to educational industrial automation simulation.

The documented limitations establish a distinction between demonstrated functionality, unverified behavior, and the additional engineering requirements associated with production industrial control systems.
