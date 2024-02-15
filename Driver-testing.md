### Prerequisites
* Install [Visual Studio](https://visualstudio.microsoft.com/).
* Install [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).
* Built the driver, so that you already have `MouseMirror.sys`/`MouseMirror.inf` and `TailLight.sys`/`TailLight.inf` available.

Drivers should be **tested on a _separate_ computer**, since malfunctioning drivers might crash the system. Driver debugging furthermore require running the debugger on a separate computer, since breaking execution will freeze the tested computer.

The `TailLight` driver will install itself on the top of the existing "HID-compliant vendor-defined device" driver for `HID\VID_045E&PID_082A&MI_01&Col05`:
![image](https://github.com/forderud/IntelliMouseDriver/assets/2671400/e9a4a3d6-35f9-4139-8cc6-d259f14fa85c)

Microsoft [driver selection](https://learn.microsoft.com/nb-no/windows-hardware/drivers/install/step-2--a-driver-for-the-device-is-selected) documentation.

## Target computer configuration
Steps to enable driver _loading_:
* Disable Secure Boot in UEFI/BIOS.
* Enable test-signed drivers: [`bcdedit /set testsigning on`](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option)

### Steps to enable driver _debugging_ (optional)
* Enable kernel debugging: `bcdedit /debug on`
* Either: Configuration of [KDNET network kernel debugging](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-network-debugging-connection-automatically) with a network cable if you have a supported NIC.
* Or: Configuration of [kernel-mode debugging over a USB 3.0 cable](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-usb-3-0-debug-cable-connection) with a [USB 3 A/A crossover cable](https://www.datapro.net/products/usb-3-0-super-speed-a-a-debugging-cable.html):
  - `bcdedit /dbgsettings usb targetname:KernelUSBConn`
  - From the host computer, connect with the WinDbg over USB to the `KernelUSBConn` target.
* Restart the target computer.
* Reconnect to the target computer using WinDbg.
* Break execution and send the following command to enable display of debug messages: `kd>` `ed nt!Kd_DEFAULT_Mask 0xff`

### Driver Verifier (optional)
[Driver verifier](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/driver-verifier) is an in-built Widows feature that monitors kernel-mode drivers to detect illegal function calls or actions that might corrupt the system. It can be enabled with the following commands:
1. Run `verifier.exe` from an admin command-prompt.
1. Select "Create standard settings".
1. Select "Select driver names from a list".
1. Select `MouseMirror.sys` and/or `taillight.sys` and click "Finish".
1. Reboot to make the changes take effect.

### Driver installation
* Run `INSTALL_*.bat` from an admin command-prompt. Click on "Install this driver software anyway" when being warned about the publisher:

![image](https://github.com/forderud/IntelliMouse/assets/2671400/531f11ea-5d53-4b04-8161-2a4cba76c652)
* It's also possible to install the driver manually from "Device Manager" by navigating to the "HID-compliant vendor-defined device" with `HID\VID_045E&PID_082A&MI_00&Col01` and `HID\VID_045E&PID_082A&MI_01&Col05` hardware ID. Right-click on the relevant device, and select "Update driver". Click on "Browse my computer for drivers". Click on "Let me pick from a list...". Click on "Have Disk..." and select MouseMirror.inf or TailLight.inf in the file system.

### Driver uninstallation:
* Run `UNINSTALL_*.bat` from an admin command-prompt.
* It's also possible to uninstall the driver manually from "Device Manager".

### Driver testing (WMI provider)
Example output when running the WMI test scripts:
```
>powershell -file MouseMirror.ps1
IntelliMouse device:
  InstanceName: HID\VID_045E&PID_082A&MI_00&Col01\7&bb7cab7&0&0000_0
  Active: True
  Flipping: LeftRight=False, UpDown=False
Enabling flipping of mouse movement...
Storing changes...
```

```
>powershell -file TailLight.ps1
IntelliMouse device:
  InstanceName: HID\VID_045E&PID_082A&MI_01&Col05\7&181f730b&0&0004_0
  Active: True
  Color: 0
  Changing color to ff0000
Storing changes...
```

### Driver testing (safety control)
From the Microsoft Mouse & Keyboard Center, try to change the tail-light to `white`:
![MouseKeyboardCenter](https://github.com/forderud/IntelliMouseDriver/assets/2671400/44a22e42-c732-451e-9982-4178bb35ce70)

Observe that the tail-light instead becomes `red` and the following error is added to the Windows Event "System" log:
![EventViewer](https://github.com/forderud/IntelliMouseDriver/assets/2671400/ba2bc6ce-e9be-43ec-a3ed-0570220fff86)
![IMG_8405](https://github.com/forderud/IntelliMouseDriver/assets/2671400/9800fc7c-7568-4def-a711-ea23745fa747)
