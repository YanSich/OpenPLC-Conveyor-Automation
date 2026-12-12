# Control Logic

## 1. Overview

The conveyor controller is implemented using IEC 61131-3 Ladder Logic (LD) within OpenPLC.

The controller consists of eight rungs and thirteen declarations, incorporating motor control, rising-edge detection, startup protection, fault management, and persistent fault storage.

The design prioritizes deliberate operator commands, predictable state transitions, and prevention of unintended motor activation under the tested conditions.

## 2. Variable Declarations

### 2.1 Digital Inputs

| Variable | Type | Initial Value | Description |
|---|---|---|---|
| START_BUTTON | BOOL | FALSE | Motor activation request |
| STOP_BUTTON | BOOL | TRUE | Stop circuit status |
| FAULT_DETECTED | BOOL | FALSE | External fault indication |
| RESET_BUTTON | BOOL | FALSE | Manual fault reset request |

The Stop input follows the logical behavior of a normally closed physical pushbutton. A TRUE value represents an intact, released Stop circuit, while FALSE represents a Stop request or simulated signal interruption.

The fault input uses active-high logic, where TRUE represents a detected fault.

### 2.2 Digital Outputs

| Variable | Type | Initial Value | Description |
|---|---|---|---|
| MOTOR | BOOL | FALSE | Conveyor motor control command |
| FAULT_LIGHT | BOOL | FALSE | Fault warning indication |

### 2.3 Internal Variables

| Variable | Type | Initial Value | Description |
|---|---|---|---|
| START_PULSE | BOOL | FALSE | Single-cycle Start request |
| STARTUP_READY | BOOL | FALSE | Startup readiness flag |
| RESET_PULSE | BOOL | FALSE | Single-cycle Reset request |
| RESET_READY | BOOL | FALSE | Reset startup authorization flag |
| FAULT_LATCHED | BOOL | FALSE | Retained fault state |

FAULT_LATCHED is declared with the RETAIN attribute and is supported by the Runtime's persistent storage configuration.

Its declared initial value does not override a successfully restored retained value during normal retained-state recovery.

### 2.4 Function Block Instances

| Instance | Type | Description |
|---|---|---|
| StartEdge | R_TRIG | Start rising-edge detection |
| ResetEdge | R_TRIG | Reset rising-edge detection |

![Controller variable declarations](../images/02-variable-declarations.png)

## 3. Ladder Logic Fundamentals

The controller uses the following Ladder Logic elements:

| Element | Function |
|---|---|
| Normally Open contact (NO) | Conducts when its associated Boolean value is TRUE |
| Normally Closed contact (NC) | Conducts when its associated Boolean value is FALSE |
| Standard coil | Updates its associated variable according to rung continuity |
| Set coil (S) | Sets a variable to TRUE when energized |
| Reset coil (R) | Sets a variable to FALSE when energized |
| R_TRIG | Detects a FALSE-to-TRUE transition |
| Parallel branch | Provides an alternative logical path |
| Series contacts | Require multiple conditions to be satisfied |

Physical contact construction and Ladder Logic contact instructions are distinct concepts.

For example, the simulated normally closed physical Stop button is represented by a normally open Ladder Logic contact because normal operation requires STOP_BUTTON to be TRUE.

## 4. Ladder Logic Implementation

### Rungs 1–4

![Ladder Logic rungs 1 through 4](../images/01-ladder-logic-rungs-1-4.png)

### Rung 1 — Start Edge Detection

**Purpose:** Convert a Start button transition into a single-cycle activation request.

The START_BUTTON signal is passed to the StartEdge rising-edge detection function block.

When the input transitions from FALSE to TRUE, the function block activates START_PULSE for one execution cycle.

Holding the Start button does not continuously generate new Start requests.

This prevents a previously held Start command from automatically initiating another motor activation after a Stop or fault condition is cleared.

### Rung 2 — Fault Detection and Latching

**Purpose:** Record a detected fault until an authorized reset occurs.

When FAULT_DETECTED becomes TRUE, a normally open contact energizes the Set coil associated with FAULT_LATCHED.

The fault remains latched even after FAULT_DETECTED returns to FALSE.

The disappearance of the triggering condition is therefore not sufficient to restore normal operation.

### Rung 3 — Reset Edge Detection

**Purpose:** Require a deliberate Reset button transition.

The RESET_BUTTON signal is passed to the ResetEdge rising-edge detection function block.

A FALSE-to-TRUE transition generates RESET_PULSE for one execution cycle.

This prevents a continuously held Reset command from repeatedly attempting to clear a fault.

### Rung 4 — Fault Reset

**Purpose:** Clear the latched fault only when the required reset conditions are satisfied.

The Reset coil associated with FAULT_LATCHED is energized when all of the following conditions are TRUE:

- RESET_PULSE is TRUE.
- FAULT_DETECTED is FALSE.
- RESET_READY is TRUE.

The reset condition can be expressed as:

    Reset permitted = RESET_PULSE AND NOT FAULT_DETECTED AND RESET_READY

An active fault cannot be cleared through the Reset button.

A Reset button held during controller initialization is also prevented from immediately clearing a retained fault.

### Rungs 5–8

![Ladder Logic rungs 5 through 8](../images/01-ladder-logic-rungs-5-8.png)

### Rung 5 — Motor Control

**Purpose:** Control motor activation, continued operation, and deactivation.

The motor control rung consists of two parallel branches followed by shared operating conditions.

The upper branch provides the activation path:

- START_PULSE must be TRUE.
- STARTUP_READY must be TRUE.
- RESET_BUTTON must be FALSE.

The lower branch provides the seal-in path through the existing MOTOR state.

Both branches are subject to the following shared conditions:

- STOP_BUTTON must be TRUE.
- FAULT_LATCHED must be FALSE.

The motor control logic can be expressed as:

    MOTOR_next =
        STOP_BUTTON
        AND NOT FAULT_LATCHED
        AND (
            (START_PULSE AND STARTUP_READY AND NOT RESET_BUTTON)
            OR MOTOR_current
        )

The seal-in branch maintains the motor output after the Start button is released.

Placing the Stop and fault conditions after the parallel branches ensures that either condition can interrupt both motor activation and continued operation.

The Reset restriction is placed exclusively within the activation branch. A Reset request inhibits a new motor activation without independently interrupting an already running motor.

### Rung 6 — Startup Protection

**Purpose:** Prevent an already held Start button from initiating motor operation during controller initialization.

STARTUP_READY is initially FALSE.

The Set coil associated with STARTUP_READY is energized when:

- START_BUTTON is FALSE.
- STOP_BUTTON is TRUE.

Once these conditions have been observed, STARTUP_READY remains TRUE during normal execution.

Because this rung follows the motor control rung, the startup authorization flag is evaluated by the motor control logic before being armed during that execution cycle.

STARTUP_READY is not retained across controller initialization.

### Rung 7 — Fault Indication

**Purpose:** Provide a visual representation of the latched fault state.

A normally open FAULT_LATCHED contact controls the standard FAULT_LIGHT coil.

The output directly follows the latched fault state:

    FAULT_LIGHT = FAULT_LATCHED

The warning indication remains active after the triggering fault disappears and is cleared when the fault latch is successfully reset.

### Rung 8 — Reset Startup Protection

**Purpose:** Prevent an already held Reset button from automatically clearing a retained fault during initialization.

RESET_READY is initially FALSE.

A normally closed RESET_BUTTON contact energizes the Set coil associated with RESET_READY when the Reset button is released.

Once armed, RESET_READY remains TRUE during normal execution.

The operator must release an initially held Reset button before a subsequent rising-edge Reset request can clear a fault.

RESET_READY is not retained across controller initialization.

## 5. Controller Operating States

The following states describe the controller's observable behavior. They are conceptual operating states rather than an explicitly implemented state machine.

| Operating State | MOTOR | FAULT_LATCHED | FAULT_LIGHT |
|---|---|---|---|
| Normal idle | FALSE | FALSE | FALSE |
| Normal operation | TRUE | FALSE | FALSE |
| Active fault | FALSE | TRUE | TRUE |
| Fault removed, awaiting reset | FALSE | TRUE | TRUE |
| Successful fault reset | FALSE | FALSE | FALSE |

Following a successful fault reset, the motor remains inactive until a new valid Start request is received.

## 6. Fault Recovery Sequence

```mermaid
flowchart TD
    A[Normal Operation] --> B[Fault Detected]
    B --> C[Motor OFF and Fault Latched]
    C --> D{Fault Still Present?}
    D -->|Yes| C
    D -->|No| E[Await Manual Reset]
    E --> F{Valid Reset Request?}
    F -->|No| E
    F -->|Yes| G[Clear Fault Latch]
    G --> H[Motor Remains OFF]
    H --> I{Valid New Start Request?}
    I -->|No| H
    I -->|Yes| A
```

The recovery sequence separates removal of the triggering fault, clearing of the fault latch, and restarting of the conveyor.

A successful reset restores eligibility for operation but does not itself command motor activation.

![Latched fault awaiting manual reset](../images/05-fault-latched.png)

## 7. Retained and Non-Retained State

Only FAULT_LATCHED is explicitly configured for retention.

| Variable | Retained |
|---|---|
| FAULT_LATCHED | Yes |
| MOTOR | No |
| STARTUP_READY | No |
| RESET_READY | No |
| START_PULSE | No |
| RESET_PULSE | No |

The design preserves stored fault information while requiring operational authorization to be established again following controller initialization.

The fault warning output is reconstructed from the retained fault state during program execution.

Persistent storage is configured with a five-second save interval. Consequently, retention of a newly changed fault state during an unexpected interruption before the next storage operation is not guaranteed.

## 8. Design Rationale

| Design Decision | Rationale |
|---|---|
| Motor seal-in branch | Maintain operation after Start is released |
| Shared Stop condition | Interrupt both motor activation and continued operation |
| Rising-edge Start detection | Require a new Start request |
| Set and Reset fault coils | Preserve fault state independently of the triggering input |
| Shared fault interlock | Prevent activation and continued operation during a latched fault |
| Rising-edge Reset detection | Prevent repeated reset attempts from a held button |
| Startup readiness flags | Reject initially held operator commands |
| Persistent fault storage | Preserve stored fault information across tested restarts |
| Standard fault indication coil | Keep the warning output synchronized with the fault latch |

## 9. Implementation Boundaries

The controller implements software-based operational interlocks within a simulated environment.

It does not implement physical motor feedback, safety-rated emergency stops, electrical isolation, maintenance lockout/tagout, or authenticated technician authorization.

The Reset input represents a deliberate operator command, not an access-controlled maintenance mechanism.

Startup protection was evaluated using controlled software initialization experiments. Physical input continuity during power restoration and scan-level transient behavior were not independently verified.

The implementation must not be interpreted as a safety-certified industrial control system.

Refer to the test results and known limitations documents for additional validation details.
