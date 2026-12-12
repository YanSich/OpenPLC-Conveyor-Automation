# Troubleshooting

## 1. Overview

This document records technical issues encountered during the development, deployment, and validation of the conveyor controller.

Each issue is documented according to its observed symptoms, investigation, resolution or workaround, and validation status.

## 2. Issue Register

| ID | Issue | Status |
|---|---|---|
| TS-01 | OpenPLC Editor sandbox initialization failure | Workaround implemented |
| TS-02 | Rising-edge pulses not visible in debugger | Resolved through diagnostic testing |
| TS-03 | Debugger forces not preserved across controller restarts | Alternative testing method implemented |
| TS-04 | Retained fault state lost after controller restart | Resolved |
| TS-05 | Forced motor output invalidating functional testing | Resolved |

---

## 3. TS-01 — OpenPLC Editor Sandbox Initialization Failure

### Symptoms

OpenPLC Editor failed to launch from its Linux AppImage distribution.

The terminal reported a Chromium SUID sandbox configuration error involving the chrome-sandbox helper binary.

### Investigation

The application terminated before its graphical interface became available.

The reported error indicated a problem with the sandbox helper's ownership or permissions rather than with the PLC program or Runtime container.

### Temporary Workaround

The Editor was launched using the following command:

```bash
~/Applications/OpenPLC.Editor-4.3.4.AppImage --no-sandbox
```

### Validation

The Editor launched successfully, allowing normal project development and Runtime communication.

### Security Considerations

The --no-sandbox argument disables Chromium sandbox protections.

This workaround was used within a dedicated educational virtual machine and should not be considered a permanent or security-equivalent solution.

The application should not be executed as root, and untrusted content should not be processed while sandbox protections are disabled.

### Status

Workaround implemented. The underlying sandbox configuration issue remains unresolved.

---

## 4. TS-02 — Rising-Edge Pulses Not Visible in Debugger

### Symptoms

The START_PULSE variable appeared to remain FALSE in the debugger even when the Start button was activated.

This initially made it difficult to determine whether the R_TRIG function block was operating correctly.

### Investigation

The R_TRIG function block generates an output pulse for a single execution cycle following a FALSE-to-TRUE transition.

The debugger's display refresh behavior may prevent such short-lived signals from being observed directly.

The configured controller task interval is 20 milliseconds, although actual execution and debugger refresh timing were not measured.

### Diagnostic Method

A temporary Boolean variable named PULSE_DETECTED was introduced.

A Set coil associated with this variable was activated by START_PULSE.

This allowed the occurrence of a short-lived pulse to be recorded and observed after the original pulse had ended.

### Validation

The diagnostic variable successfully recorded the Start pulse.

The temporary variable and diagnostic rung were removed after testing.

### Status

Resolved through diagnostic instrumentation.

### Engineering Lesson

A signal that is not visible through a monitoring interface is not necessarily absent.

Temporary diagnostic logic can help capture events that occur faster than the monitoring interface can display them.

---

## 5. TS-03 — Debugger Forces Lost Across Controller Restarts

### Symptoms

Attempts to simulate a continuously held Start button during controller initialization were unsuccessful using debugger forces alone.

Following a PLC restart, the input returned to its configured initial value.

In one experiment, the debugger continued displaying a force indicator despite the observed variable value having changed.

### Investigation

The experiments did not establish that the forced input remained continuously active throughout controller initialization.

Consequently, the observed motor state could not independently validate held-input startup protection.

The exact lifecycle of debugger forces across controller restarts was not established.

### Alternative Testing Method

Separate temporary project copies were created to simulate the required initialization conditions.

For the Start startup experiment:

- START_BUTTON initial value was changed to TRUE.
- STARTUP_READY remained initially FALSE.
- MOTOR remained initially FALSE.

For the Reset startup experiment:

- RESET_BUTTON initial value was changed to TRUE.
- FAULT_LATCHED initial value was changed to TRUE.
- RESET_READY remained initially FALSE.
- Persistent storage was disabled in the temporary test copy.

The original controller was preserved separately.

### Validation

Both temporary startup experiments produced the expected settled controller states and controlled recovery behavior.

The original project configuration was restored following testing.

### Status

Alternative testing method implemented.

Physical held-input behavior during controller initialization remains unverified.

### Engineering Lesson

A test procedure must establish the conditions it claims to evaluate.

When a testing mechanism cannot reliably reproduce those conditions, the procedure must be modified or its limitations explicitly documented.

---

## 6. TS-04 — Retained Fault State Lost After Controller Restart

### Symptoms

During restart test RT-01, the FAULT_LATCHED variable returned to FALSE following a PLC Stop/Run operation.

FAULT_LIGHT also returned to FALSE.

This occurred despite FAULT_LATCHED being declared with the RETAIN attribute.

### Expected Behavior

An unacknowledged fault should remain latched across the tested controller restart conditions.

### Investigation

The following experiments were performed:

| Experiment | Observed Result |
|---|---|
| Exit and re-enter Debug mode without restarting the PLC | Fault remained latched |
| Restart the PLC after exiting Debug mode | Fault state was lost |
| Restart the PLC while remaining in Debug mode | Fault state was lost |

These observations isolated the issue to controller restart behavior rather than simply leaving Debug mode.

Independent research identified an additional persistent storage configuration within OpenPLC Editor.

Persistent storage was disabled.

### Root Cause

The RETAIN declaration alone was insufficient to preserve the fault state under the existing Runtime configuration.

Persistent storage also needed to be enabled.

### Resolution

The following configuration was applied under Device > Persistent Storage:

| Parameter | Configuration |
|---|---|
| Keep retained variables on the device | Enabled |
| File location | Runtime default |
| Save interval | 5 seconds |
| Retained variable | FAULT_LATCHED |

The controller was rebuilt and uploaded following the configuration change.

![Persistent storage configuration](../images/03-persistent-storage.png)

### Validation

The original restart experiment was repeated successfully.

Additional testing verified fault persistence across a restart of the existing Docker container.

| Configuration | PLC Stop/Run | Docker Restart |
|---|---|---|
| RETAIN only | FAIL | Not tested |
| RETAIN with persistent storage enabled | PASS | PASS |

A subsequent recovery test confirmed that the retained fault could be acknowledged normally and that regular conveyor operation could resume following a fresh Start command.

### Remaining Limitations

Persistent storage uses a periodic save interval.

A newly changed fault state may not yet have been written to storage when an unexpected interruption occurs.

Abrupt power loss and Docker container deletion or recreation were not tested.

### Status

Resolved under the tested restart conditions.

### Engineering Lesson

Correct application logic does not guarantee correct system behavior.

Runtime configuration, execution environment, and storage mechanisms must also be considered when investigating unexpected results.

---

## 7. TS-05 — Forced Output Invalidating Functional Testing

### Symptoms

During the initial Stop priority test, the MOTOR output remained TRUE despite activation of the Stop command.

### Investigation

The MOTOR output had been manually forced to TRUE through the debugger.

This prevented the test from demonstrating whether the controller could independently deactivate the motor output.

The unexpected observation was therefore caused by the testing procedure rather than an established defect in the Ladder Logic.

### Resolution

The output force was released.

The test was repeated by manipulating only the simulated input variables and observing the resulting motor output.

### Validation

Stop priority was successfully verified with the motor initially stopped and with the motor initially running.

### Status

Resolved.

### Engineering Lesson

Functional testing must distinguish between input manipulation and output observation.

Forcing an output can override the behavior that the test is intended to evaluate, producing misleading results.

---

## 8. Troubleshooting Methodology

The following general methodology was applied throughout the project:

1. Identify the unexpected behavior.
2. Establish the expected behavior.
3. Reproduce the issue.
4. Isolate relevant variables and system components.
5. Investigate potential causes.
6. Implement a targeted correction or workaround.
7. Repeat the original experiment.
8. Document the results and remaining limitations.

A successful correction was established through repeated testing rather than configuration changes alone.

## 9. Conclusion

The troubleshooting process demonstrated the importance of distinguishing between application defects, runtime configuration problems, monitoring limitations, and invalid testing procedures.

The retained-memory issue was independently investigated and resolved through research, configuration changes, and experimental validation.

All observed controller functionality failures were addressed within the defined project scope.

The Editor sandbox issue remains subject to a temporary workaround, and the limitations of simulated startup testing remain documented.
