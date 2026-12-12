# Deployment Guide

## 1. Overview

This document describes the environment preparation, project configuration, compilation, deployment, and operation of the simulated conveyor belt controller.

The deployment procedure is based on the original development environment.

## 2. Prerequisites

The following software components are required:

| Component | Version |
|---|---|
| VMware Workstation | Compatible version |
| Ubuntu Desktop | 26.04 |
| Docker Engine | Compatible version |
| OpenPLC Editor | 4.3.4 |
| OpenPLC Runtime | 4.3.2 |
| Git | Optional for downloading the repository |

Virtualization is not strictly required. However, a dedicated virtual machine is recommended to separate the development environment from the primary workstation.

## 3. Environment Preparation

### 3.1 Ubuntu Virtual Machine

Create an Ubuntu virtual machine using VMware Workstation and complete the operating system installation.

Update the installed packages:

```bash
sudo apt update
sudo apt upgrade
```

### 3.2 Docker Installation

Install Docker Engine using the official installation instructions for the applicable Ubuntu release.

Official documentation:

https://docs.docker.com/engine/install/ubuntu/

Verify the installation:

```bash
sudo docker --version
sudo docker info
```

### 3.3 OpenPLC Runtime

The original development environment used the following container image:

```text
ghcr.io/autonomy-logic/openplc-runtime:latest
```

Download the image:

```bash
sudo docker pull ghcr.io/autonomy-logic/openplc-runtime:latest
```

Create and start the Runtime container:

```bash
sudo docker run -d \
  --name openplc-runtime \
  -p 127.0.0.1:8443:8443 \
  ghcr.io/autonomy-logic/openplc-runtime:latest
```

The published Runtime port is restricted to the local loopback interface.

Verify the container status:

```bash
sudo docker ps
```

Inspect the Runtime logs if necessary:

```bash
sudo docker logs openplc-runtime
```

The latest image tag is mutable and may no longer correspond to Runtime v4.3.2. An exact image digest was not recorded during the original development process.

### 3.4 OpenPLC Editor

Obtain OpenPLC Editor v4.3.4 from the official OpenPLC distribution channels.

The original environment used the Linux AppImage distribution, stored in:

```text
~/Applications/OpenPLC.Editor-4.3.4.AppImage
```

Grant execution permission:

```bash
chmod +x ~/Applications/OpenPLC.Editor-4.3.4.AppImage
```

Launch the Editor:

```bash
~/Applications/OpenPLC.Editor-4.3.4.AppImage
```

If the application encounters a Chromium sandbox initialization error, refer to the troubleshooting documentation.

## 4. Obtaining the Project

Clone the repository using its GitHub HTTPS clone URL:

```bash
git clone https://github.com/YanSich/OpenPLC-Conveyor-Automation.git
cd OpenPLC-Conveyor-Automation
```

Alternatively, download and extract the repository using GitHub's Download ZIP functionality.

The native OpenPLC project is located within:

```text
src/
```

Generated compilation artifacts are intentionally excluded from the repository and must be regenerated through the Editor.

## 5. Opening the Project

1. Launch OpenPLC Editor.
2. Open the existing project located within the repository's src directory.
3. Open the main Ladder Logic program.
4. Verify that all eight rungs and thirteen variable declarations are present.

The internal OpenPLC project name is LOTUS_Conveyor_Control.

The public repository name differs from the internal project name intentionally.

## 6. Runtime Configuration

Navigate to Device > Configuration within OpenPLC Editor.

Verify the following settings:

| Parameter | Value |
|---|---|
| Target device | OpenPLC Runtime v4 |
| Runtime IP address | 127.0.0.1 |
| Program | main |
| Cyclic task interval | 20 ms |

Connect the Editor to the Runtime.

Confirm that the connection is successfully established before attempting deployment.

## 7. Persistent Storage Configuration

Navigate to Device > Persistent Storage.

Verify the following configuration:

| Parameter | Value |
|---|---|
| Keep retained variables on the device | Enabled |
| File location | Runtime default |
| Save interval | 5 seconds |

Confirm that FAULT_LATCHED is declared with the RETAIN attribute.

Both the variable declaration and persistent storage configuration are required for the fault retention behavior demonstrated during testing.

![Persistent storage configuration](../images/03-persistent-storage.png)

## 8. Compilation

Use the Editor's Build functionality to compile the project.

Review the compilation console and verify that the process completes without errors.

A successful compilation confirms that the project can be processed by the available compiler and target configuration. It does not independently validate controller behavior.

![Successful project compilation](../images/06-successful-build.png)

The publication copy of the project was successfully compiled in the original development environment.

## 9. Deployment

Once compilation and configuration have been verified:

1. Ensure the Runtime container is running.
2. Establish the Editor-to-Runtime connection.
3. Select Build and Upload.
4. Wait for compilation and deployment to complete.
5. Verify the PLC execution status under Device > Configuration.
6. Start the PLC manually if it is not already running.

The Build operation alone does not upload the controller to the Runtime.

In the tested environment, compilation could also stop an already running controller.

## 10. Initial Operational Verification

Enter Debug mode and monitor the controller variables.

For a normal initialization without a previously retained fault, the expected settled values are:

| Variable | Expected Value |
|---|---|
| START_BUTTON | FALSE |
| STOP_BUTTON | TRUE |
| FAULT_DETECTED | FALSE |
| RESET_BUTTON | FALSE |
| MOTOR | FALSE |
| FAULT_LIGHT | FALSE |
| START_PULSE | FALSE |
| STARTUP_READY | TRUE |
| RESET_PULSE | FALSE |
| RESET_READY | TRUE |
| FAULT_LATCHED | FALSE |

STARTUP_READY and RESET_READY are initially declared as FALSE and become TRUE after their respective arming conditions are observed.

If a previously stored fault is restored, FAULT_LATCHED and FAULT_LIGHT are expected to remain TRUE, while MOTOR remains FALSE.

A retained fault must not be treated as an initialization error merely because it differs from the normal fault-free state.

## 11. Basic Functional Verification

Perform the following sequence from a normal fault-free idle state.

| Action | Expected Result |
|---|---|
| Force START_BUTTON TRUE | MOTOR becomes TRUE |
| Force START_BUTTON FALSE | MOTOR remains TRUE |
| Force STOP_BUTTON FALSE | MOTOR becomes FALSE |
| Force STOP_BUTTON TRUE | MOTOR remains FALSE |
| Force FAULT_DETECTED TRUE | FAULT_LATCHED and FAULT_LIGHT become TRUE |
| Force FAULT_DETECTED FALSE | Fault remains latched |
| Force RESET_BUTTON TRUE | Fault latch and warning indication clear |
| Force RESET_BUTTON FALSE | MOTOR remains FALSE |

Release all input forces after completing the verification.

Only simulated input variables should be forced during functional testing. Output and internal variables should be observed rather than overridden.

Refer to the formal test documentation for more extensive validation procedures.

## 12. Routine Environment Operation

### Starting the Environment

Start the existing Runtime container:

```bash
sudo docker start openplc-runtime
```

Verify its status:

```bash
sudo docker ps
```

Launch OpenPLC Editor, open the project, and reconnect to the Runtime.

Verify the PLC execution status before entering Debug mode.

### Restarting the Runtime

```bash
sudo docker restart openplc-runtime
```

After restarting, reconnect the Editor and verify the controller state.

### Shutting Down the Environment

1. Return the simulated controller to an appropriate idle state.
2. Release all debugger forces.
3. Exit Debug mode.
4. Stop the PLC if required.
5. Close OpenPLC Editor.

Stop the Runtime container:

```bash
sudo docker stop openplc-runtime
```

Shut down the Ubuntu virtual machine gracefully:

```bash
sudo shutdown -h now
```

## 13. Recovery and Reproducibility

The repository preserves the native OpenPLC project files, device configuration, Ladder Logic implementation, documentation, and testing evidence.

It does not preserve:

- The Ubuntu virtual machine.
- Installed applications.
- Docker container filesystem contents.
- Previously deployed Runtime state.
- Historical retained fault values.
- Local authentication credentials.
- Generated compilation artifacts.

A replacement environment must therefore be configured before the controller can be deployed again.

The publication copy was successfully opened and compiled within the original development environment. Complete deployment into a newly created environment was not independently tested.

These instructions represent a reconstruction procedure rather than a verified automated installation process.

## 14. Safety Notice

This deployment procedure is intended exclusively for educational software simulation.

The controller must not be connected to physical industrial equipment without appropriate engineering review, hardware integration, risk assessment, and safety validation.
