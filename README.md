# USBGuard Kernel Module

## Overview
The USB Device Guard Kernel Module is a Linux kernel module designed to provide a robust, low-level mechanism for monitoring and restricting USB device connections. This project focuses on enhancing system security by implementing access control based on specific device identifiers, namely the Vendor ID (VID), Product ID (PID), and serial numbers. Unauthorized devices are blocked during the connection phase, preventing potential security breaches or malware injection. The module features dynamic rule configuration managed through the sysfs interface and supports static rule loading from a dedicated configuration file (/etc/usbguard.rules) upon initialization. Detailed connection, disconnection, and access decisions are logged to the kernel ring buffer for auditing purposes.


---

## Features

This project provides layered security and flexible management:

1.  **Immediate Security Enforcement:** Unauthorized USB devices are blocked immediately upon connection (`-EACCES`) before the operating system assigns them resources [5-7].
2.  **Dynamic Rule Configuration:** Allowed Vendor ID/Product ID (VID/PID) rules can be added or viewed dynamically via the `/sys/kernel/usbguard/rules` interface, allowing real-time security policy updates [1, 2, 8].
3.  **Serial Number Blacklisting:** It identifies and blocks specific USB devices by matching their unique serial numbers against a block list managed via `/sys/kernel/usbguard/blocked_serials` [1, 9].
4.  **Static Rule File Support:** On module initialization (`usbguard_init`), rules are loaded from the configuration file `/etc/usbguard.rules`, which supports comments (`#`) and empty lines for organization [7, 10].
5.  **Advanced USB Checks:** Enforcement includes checks against VID/PID, serial number, and basic monitoring of device interface classes, such as USB mass storage [7, 8].
6.  **Comprehensive Logging:** All device connection, disconnection, acceptance, and rejection decisions are logged to the kernel ring buffer (`dmesg`) for security auditing [1, 11].


---

## Requirements
*   **Operating System:** Linux distribution.
*   **Kernel Version:** Linux kernel version 4.0 or later (Tested successfully on kernel **6.12.11**).
*   **Privileges:** Root privileges are required for building, loading, and interacting with the `sysfs` management interfaces.
*   **Dependencies:** Standard build tools (`make`, C compiler).

---

## Installation

1. **Go the Repository Directory**

2. **Install the Module and Setup Environment**:
   ```bash
   sudo ./install.sh
   ```

3. **Verify the Module**:
   ```bash
   lsmod | grep usbguard
   ```

2.  **Install the Module and Setup Environment:**

    The `install.sh` script builds the module, copies the default rules file to `/etc/usbguard.rules`, copies the compiled module (`usbguard.ko`) to the kernel directory (`/lib/modules/$(uname -r)/extra`), runs `depmod`, and loads the module via `modprobe`.

    ```bash
    sudo ./install.sh
    # Expected output: "USBGuard module installed and configured successfully."
    ```

3.  **Verify the Module:**

    ```bash
    lsmod | grep usbguard
    ```

## Usage

### Adding Rules (Static)

To allow a device permanently, edit the configuration file. The file format is `VID PID` (4-digit hexadecimal):

```bash
# Edit /etc/usbguard.rules
# Example entry: Allow specific USB device
1234 5678
```
### Adding Rules (Dynamic via sysfs)
To add a rule without reloading the module (e.g., for device VID 0951 and PID 1643):
```bash
echo "0951 1643" | sudo tee /sys/kernel/usbguard/rules
```

Verify the rules loaded in the kernel:
```bash
cat /sys/kernel/usbguard/rules
```

Logging and Monitoring
Monitor real-time security decisions and events using the kernel log:
```bash
sudo dmesg -w | grep usbguard
```

### Unloading the Module
To remove the module from the kernel:
```bash
sudo rmmod usbguard
```

---

## File Structure
- `usbguard.c`: Main source file containing the kernel module implementation.
- `Makefile`: Build script for compiling and managing the kernel module.
- `usbguard.rules`: Default rule file with sample configurations.
- `install.sh`: Installation script to set up the environment and copy necessary files.
- `README.md`: Documentation for the project.

---

## Architecture

### Rule Management
- Rules are loaded from `/etc/usbguard.rules` on module initialization.
- The file supports comments (lines starting with `#`) and empty lines.
- Rules define allowed USB devices using VID/PID format.

### USB Event Handling
- **Probe Function**: Triggered when a USB device is connected. Performs rule matching and advanced checks (class and serial number).
- **Disconnect Function**: Triggered when a USB device is disconnected. Logs the event.

### Logging and Security
- Logs unauthorized connection attempts and authorized device connections.
- Blocks devices based on matching rules, class checks, or blocked serial numbers.

### Dynamic Rule Management
Rules are stored dynamically in the kernel and managed through the rule file:
- **Rule File Loading**: Rules are read from `/etc/usbguard.rules`.
- **Rule Matching**: Each connected device is checked against the stored rules.

---

### Limitations
- Rule Capacity: The maximum number of rules is currently set internally to MAX_RULES 128.
- Manual Persistence: Rules added via sysfs are not automatically saved to /etc/usbguard.rules and must be manually updated in the file if persistence across reboots is required.
- Check Scope: Checks are currently limited to VID/PID, device class, and serial number.

---
