# disk_navigator

Low-level tools for probing filesystem structures, managing partitions, and monitoring system disk integrity.

disk\_navigator provides a suite of low-level utilities designed for deep examination and management of disk systems, focusing on partition handling, filesystem structure analysis, and hardware/system topology monitoring.

## Features

### Filesystem and Partition Analysis
The core functionality focuses on parsing complex disk structures to understand the underlying layout and contents:
*   **Superblock Parsing:** Tools to interpret filesystem superblock descriptors (`superblock_parser.c`, `core/superblock_descriptor.c`).
*   **Filesystem Probing:** Implementation for probing various filesystems, including exFAT detection (`exfat_probe.c`) and system structure identification.
*   **Partition Management:** Utilities for iterating through partition layouts (`fdisk_iter.c`) and calculating partition sizes (`partition_resizer.c`).
*   **Disk Dumping:** Functionality to dump raw disk data (`disk/disk_dump.c`).

### System and Volume Integrity
The repository includes components for monitoring advanced system configurations and storage volume integrity:
*   **LVM Topology Management:** Tools for probing and understanding Logical Volume Manager topology (`core/lvm_topology.c`).
*   **DRBD Monitoring:** Mechanisms for probing Distributed Reliable Device (DRBD) setups (`drbdmanage_probe.c`).
*   **System Event Probing:** Components designed to monitor low-level system events using mechanisms like `eventfdprobe` and general uptime/state queries.

### Hardware and System Interaction
Tools are implemented to interact with physical systems, BIOS settings, and network data:
*   **BIOS Setting Adjustment:** Capabilities for applying and modifying basic BIOS settings (`power_tweaker_apply_bios_settings.c`).
*   **Network and State Monitoring:** Functions related to querying network addresses (`ul_netaddrq_h`, `wayland_shim.c`) and managing system locks (`libmount_lock.c`).

## Setup and Build

This project is built using C and is designed for compiling on Linux environments where direct access to hardware interaction and filesystem structures is necessary.

### Prerequisites
*   A standard Linux development environment.
*   A C compiler (e.g., GCC).

### Building the Project
The source files should be compiled together. Compilation will typically involve linking the core functionality modules:

```bash
# Compile main application components
gcc -o disk_navigator src/*.c \
    src/core/*.c \
    src/disk/*.c \
    src/network/*.c \
    src/utils/*.c \
    -Wall -Wextra
```

### Usage
The compiled executable will interact with the low-level probing and management functions to analyze disk states, monitor system integrity, and manipulate partition configurations. Detailed usage instructions for specific commands are available in related documentation files (e.g., `lastlog2_manpage`).