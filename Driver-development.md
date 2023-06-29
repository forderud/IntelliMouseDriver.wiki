## Driver development

### Prerequisites
* Install [Visual Studio](https://visualstudio.microsoft.com/).
* Install [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).
* Built the driver, so that you already have `firefly.sys` and `firefly.inf` available.

Drivers should be **tested on a _separate_ computer**, since malfunctioning drivers might crash the system. Driver debugging furthermore require running the debugger on a separate computer, since breaking execution will freeze the tested computer.

### Target computer configuration
Steps to configure the *target* computer for driver testing:
* Disable Secure Boot in UEFI/BIOS.
* Enable test-signed drivers: [`bcdedit /set testsigning on`](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option).
* Configuration of [kernel-mode debugging over a USB 3.0 cable](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-a-usb-3-0-debug-cable-connection) with a USB 3 A/A crossover cable:
  - `bcdedit /debug on`
  - `bcdedit /dbgsettings usb targetname:KernelUSBConn`
* From the host computer, connect with the WinDbg over USB to the `KernelUSBConn` target.
* Restart the target computer.
* Reconnect to the target computer using WinDbg.
* Break execution and send the following command to enable display of debug messages: `kd>ed nt!Kd_DEFAULT_Mask 0xff`.

### Driver installation
Driver installation:
* Open "Device Manager".
* Switch to "Devices by connection" view.
* Navigate to the "HID-compliant vendor-defined device" with `HID\VID_045E&PID_082A&MI_01&Col05` hardware ID.
![image](https://github.com/forderud/IntelliMouse/assets/2671400/7421aee0-5b64-4251-938f-c4e88c85e1b7)
* Right-click on the relevant device, and select "Update driver".
* Click on "Browse my computer for drivers".
* Click on "Let me pick from a list...".
* Click on "Have Disk..." and select `firefly.inf` in the file system:

![image](https://github.com/forderud/IntelliMouse/assets/2671400/22620028-526e-4c97-a372-8ed94543c206)
* Click on "Install this driver software anyway" when being warned about the publisher:

![image](https://github.com/forderud/IntelliMouse/assets/2671400/531f11ea-5d53-4b04-8161-2a4cba76c652)

### Driver uninstallation:
* Either uninstall the driver from "Device Manager",
* or run `PNPUTIL /delete-driver firefly.inf /uninstall` from an admin command-prompt.
