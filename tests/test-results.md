# Functional Testing and Validation

## 1. Overview

This document records the functional validation of the simulated conveyor belt controller.

Testing was conducted throughout development, with dedicated validation activities during Phase 05 and additional functional and regression testing during Phase 06.

The objective was to establish whether the controller satisfied its defined operational requirements under simulated conditions.

## 2. Test Environment

| Component | Configuration |
|---|---|
| OpenPLC Editor | v4.3.4 |
| OpenPLC Runtime | v4.3.2 |
| Operating system | Ubuntu Linux |
| Runtime environment | Docker |
| Programming language | Ladder Logic |
| Configured task interval | 20 ms |
| Persistent storage interval | 5 seconds |
| Input simulation | OpenPLC debugger |
| Output observation | OpenPLC debugger |

No physical industrial equipment was connected during testing.

## 3. Testing Methodology

The following procedure was applied during functional validation:

1. Establish the required initial controller state.
2. Define the expected behavior.
3. Manipulate the relevant simulated input variables.
4. Observe the resulting output and internal variable states.
5. Compare observed behavior against the expected result.
6. Record the outcome.
7. Restore the controller to an appropriate state before subsequent testing.

Only input variables were forced during valid functional tests.

Output and internal variables were observed to determine whether the controller independently produced the expected behavior.

## 4. Test Result Classification

| Status | Definition |
|---|---|
| PASS | Observed behavior matched the expected result |
| FAIL | Observed behavior differed from the expected result |
| INVALID | The test procedure did not establish the required conditions |
| CONDITIONAL PASS | Expected behavior was observed within a restricted simulation scenario |
| NOT TESTED | The required validation was outside the tested scope |

## 5. Phase 05 — Baseline Controller Validation

The initial validation phase evaluated the controller before the introduction of fault management and persistent storage.

### 5.1 Functional Test Results

| ID | Test Case | Expected Behavior | Result |
|---|---|---|---|
| TC-01 | Initial controller state | Motor remains OFF after normal initialization | PASS |
| TC-02 | Motor activation | Valid Start request activates motor | PASS |
| TC-03 | Motor latching | Motor remains ON after Start is released | PASS |
| TC-04 | Motor deactivation | Stop request deactivates motor | PASS |
| TC-05 | Stop release | Motor remains OFF after Stop is released | PASS |
| TC-06 | Stop priority | Stop overrides Start and interrupts motor operation | PASS |
| TC-07 | Held Start during Stop release | Motor does not automatically restart | PASS |
| TC-08 | Simulated Stop circuit interruption | Loss of Stop signal deactivates motor | PASS |
| TC-09 | Controller restart | Motor remains OFF following tested restart | PASS |
| TC-10 | Held Start during initialization | Motor remains OFF until a new valid Start request | CONDITIONAL PASS |

### 5.2 Normal Motor Operation

The motor output was activated using a deliberate Start request.

After releasing the Start button, the motor remained active through the seal-in branch.

![Normal motor operation](../images/04-normal-operation.png)

### 5.3 Stop Priority

Stop priority was evaluated with the motor initially stopped and with the motor initially running.

Both valid test scenarios demonstrated the expected Stop priority behavior.

An earlier attempt was invalidated because the motor output had been manually forced to TRUE.

The output force was removed, and the test was repeated successfully using input manipulation only.

### 5.4 Simulated Stop Circuit Interruption

The normally closed Stop circuit was simulated by setting STOP_BUTTON to FALSE.

The motor output deactivated.

Restoring the Stop signal did not automatically restart the motor.

This experiment validated the controller's logical response to a missing Stop signal, not the electrical behavior of physical wiring.

### 5.5 Held Start During Initialization

Debugger forces did not reliably establish a continuously active Start input across controller restarts.

A separate temporary project copy was therefore created with START_BUTTON initialized to TRUE.

The following behavior was observed:

| Test Condition | Expected Behavior | Result |
|---|---|---|
| Start initially TRUE | Motor remains OFF | PASS |
| Start released | Startup readiness becomes TRUE; motor remains OFF | PASS |
| New Start request | Motor activates | PASS |
| Start released again | Motor remains active | PASS |
| Stop activated | Motor deactivates | PASS |
| Stop released | Motor remains OFF | PASS |

The experiment demonstrated the expected settled behavior within the modified software initialization scenario.

Physical held-input behavior during power restoration and possible scan-level output transients were not independently verified.

TC-10 is therefore classified as a conditional pass.

## 6. Phase 06 — Extended Controller Validation

Phase 06 introduced fault detection, fault latching, fault indication, manual reset, persistent storage, and Reset startup protection.

### 6.1 Fault Management

| Test Scenario | Expected Behavior | Result |
|---|---|---|
| Fault detected while motor is running | Motor deactivates and fault becomes latched | PASS |
| Start requested during latched fault | Motor remains OFF | PASS |
| Triggering fault removed | Fault remains latched | PASS |
| Fault remains latched | Warning indication remains active | PASS |
| Reset requested during active fault | Fault latch remains active | PASS |
| Valid Reset after fault removal | Fault latch and warning indication clear | PASS |
| Successful fault reset | Motor remains OFF | PASS |
| Fresh Start following successful reset | Normal motor operation resumes | PASS |

![Latched fault following removal of the triggering condition](../images/05-fault-latched.png)

### 6.2 Operator Command Restrictions

Additional testing evaluated the interaction between Start, Stop, Reset, and fault conditions.

| Test Scenario | Expected Behavior | Result |
|---|---|---|
| Held Reset during fault removal | Fault is not automatically cleared | PASS |
| New Reset request after release | Fault clears when reset conditions are satisfied | PASS |
| Start and Reset requested together | New motor activation is inhibited | PASS |
| Start held through fault recovery | Motor does not automatically restart | PASS |

## 7. Persistent Storage Validation

### 7.1 Initial Failure

During the initial controller restart experiment, FAULT_LATCHED returned to FALSE despite being declared with the RETAIN attribute.

The warning indication also cleared.

This behavior did not satisfy the defined fault retention requirement.

Investigation identified that persistent storage was disabled in the device configuration.

### 7.2 Corrective Configuration

Persistent storage was enabled with a five-second save interval.

FAULT_LATCHED remained configured with the RETAIN attribute.

The controller was rebuilt and uploaded before repeating the restart experiments.

![Persistent storage configuration](../images/03-persistent-storage.png)

### 7.3 Restart Test Results

| Test Scenario | Initial Result | Final Result |
|---|---|---|
| Exit and re-enter Debug mode | PASS | PASS |
| PLC Stop/Run restart | FAIL | PASS |
| Restart of existing Docker container | Not tested before correction | PASS |
| Manual recovery from retained fault | — | PASS |

Following the successful restart experiments, the retained fault remained active, the warning indication was restored, and the motor remained inactive.

Normal operation could resume following a valid fault reset and a new Start request.

The tests did not establish retention guarantees during abrupt power loss or before completion of a persistent storage operation.

## 8. Reset Startup Protection

A separate temporary project configuration was used to evaluate initialization with an active Reset input and an initially latched fault.

The purpose was to establish whether an already held Reset command could automatically clear the fault during controller initialization.

| Test Condition | Expected Behavior | Result |
|---|---|---|
| Reset initially TRUE | Fault remains latched | PASS |
| Reset released | Reset readiness becomes TRUE | PASS |
| New valid Reset request | Fault latch clears | PASS |
| Successful fault reset | Motor remains OFF | PASS |
| New valid Start request | Normal operation resumes | PASS |

The experiment demonstrated the expected behavior within the controlled software initialization scenario.

The original production-independent simulation configuration was restored after testing.

Physical held-input behavior during power restoration remains unverified.

## 9. Regression Testing

Following the implementation of the extended controller, the original nine baseline functional test cases were repeated.

The purpose of regression testing was to establish whether the newly introduced fault management and startup protection mechanisms had disrupted previously validated functionality.

| ID | Test Case | Final Result |
|---|---|---|
| TC-01 | Initial controller state | PASS |
| TC-02 | Motor activation | PASS |
| TC-03 | Motor latching | PASS |
| TC-04 | Motor deactivation | PASS |
| TC-05 | Stop release | PASS |
| TC-06 | Stop priority | PASS |
| TC-07 | Held Start during Stop release | PASS |
| TC-08 | Simulated Stop circuit interruption | PASS |
| TC-09 | Controller restart | PASS |

**Regression test result: 9 of 9 test cases passed.**

No regressions were observed within the tested scenarios.

## 10. Publication Copy Validation

Before publication, the native OpenPLC source files were copied into a separate repository directory.

Generated compilation artifacts were excluded.

The publication copy was independently opened and inspected within the existing development environment.

| Verification | Result |
|---|---|
| Native project opens successfully | PASS |
| Eight Ladder Logic rungs present | PASS |
| Thirteen declarations present | PASS |
| Retained fault declaration preserved | PASS |
| Persistent storage configuration preserved | PASS |
| Runtime target configuration preserved | PASS |
| Cyclic task configuration preserved | PASS |
| Compilation completes successfully | PASS |

![Successful compilation of publication copy](../images/06-successful-build.png)

The publication copy was compiled without uploading it to the Runtime.

Complete reconstruction and deployment within a newly created environment were not independently tested.

## 11. Validation Summary

| Validation Area | Final Status |
|---|---|
| Baseline conveyor functionality | PASS |
| Stop priority | PASS |
| Motor restart restrictions | PASS under tested conditions |
| Fault detection and latching | PASS |
| Fault reset restrictions | PASS |
| Persistent fault storage | PASS under tested restart conditions |
| Held-input startup protection | CONDITIONAL PASS |
| Final baseline regression testing | 9/9 PASS |
| Publication copy compilation | PASS |
| Physical hardware validation | NOT TESTED |
| Abrupt power-loss validation | NOT TESTED |
| Fresh-environment deployment | NOT TESTED |
| Industrial safety certification | NOT TESTED |

## 12. Conclusion

The controller demonstrated the expected functional behavior across the completed software-based validation scenarios.

Observed failures involving persistent storage and invalid testing procedures were investigated, corrected, and successfully retested.

The final controller satisfied the tested operational requirements without observed regressions in the baseline functional test suite.

These results establish functional validation within the defined educational simulation environment. They do not establish physical equipment safety, deterministic execution guarantees, or suitability for production industrial deployment.

Refer to known-limitations.md for the remaining validation boundaries.
