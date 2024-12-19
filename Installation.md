# <div align="center">Virtual Display Driver Installation Guide</div>

This guide provides step-by-step instructions on how to install the Virtual Display Driver (VDD) on your system. The VDD enables the creation of virtual displays, allowing you to run multiple graphical sessions or use headless displays for various applications.

<br>

---

## Table of Contents

- [Easy Installation](#easy-installation)
- [Manual Installation](#manual-installation)

<br>

---

## Easy Installation (Installer Coming Soon)

Soon, we will release an easy-to-use installer for the Virtual Display Driver. This installer will simplify the process by automatically installing the necessary drivers and dependencies for your Windows 10 or Windows 11 system.

---

### Step 1: Download the Installer

Once the installer is released, you can download it directly from the [Releases](https://github.com/VirtualDisplay/Virtual-Display-Driver/releases) page.

---

### Step 2: Run the Installer

1. **Windows 10 or Windows 11:**
   - Download and run the installer.
   - Follow the on-screen instructions to complete the installation.

---

### Step 3: Verify the Installation

Check if the Virtual Display Driver is correctly installed by running the following:

- **Device Manager:** Check "Device Manager" under "Display Adapters."
- **Settings:** Check display settings under system settings and see if the virtual displays show.

<br>

---

## Manual Installation

For those who want to manually install the Virtual Display Driver, follow these installation instructions carefully. This method is intended for advanced users who are comfortable with installing software manually.

---

### Step 1: Prerequisites

Before proceeding, ensure that your system meets the following requirements:

- **Operating System:** Windows 10 or Windows 11
- **Administrative privileges** (for installing drivers)

---

### Step 2: Download the Beta Installer

1. Go to the [Virtual Display Driver Releases](https://github.com/VirtualDisplay/Virtual-Display-Driver/releases) page.
2. Download the latest beta release for Windows.

---

### Step 3: Install the Virtual Display Driver

1. Extract the downloaded `.zip` file to a folder on your system.
2. Copy the `VirtualDisplayDriver` folder and its contents to `C:\VirtualDisplayDriver\` before installing the driver. **This step is important!**
3. If you don't want to restart the driver or device, configure the XML here.
4. **Don't install the INF file directly.** Instead, open **Device Manager**, click on any device, then click on the "Action" menu and select **Add Legacy Hardware**.
5. Select **Add hardware from a list (Advanced)**, then choose **Display adapters**.
6. Click **Have Disk...** and browse to the extracted folder to select the `.inf` file.
7. The driver should now be installed! Go to your **Display Settings** to customize the resolution of the additional displays.
8. You can enable/disable the display adapter to toggle the monitors.

---

## Troubleshooting

- If the installation fails or the driver doesn't seem to work, try reinstalling.
- If you encounter issues with the virtual display not appearing, ensure that the installer installed correctly. Uninstall through the control panel if using the installer, and then try the manual install.

For any other issues or to report a bug, please visit our [issues page](https://github.com/VirtualDisplay/Virtual-Display-Driver/issues).

---

<div align="center">**Note**: The installer is new. Please report any issues you encounter to help us iron out any bugs we need.</div>
