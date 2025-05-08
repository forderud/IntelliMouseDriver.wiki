## Firmware (FW) update alternatives
<table>
    <thead>
        <tr>
            <th>Method</th>
            <th>Description</th>
            <th>Documentation</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Included in <b>Device driver</b> (most common)</td>
            <td><b>Driver auto-updates the FW when loaded</b> (e.g. “firmware blob” in Nvidia & AMD GPU drivers)</td>
            <td><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/install/updating-device-firmware-using-windows-update">Update device firmware using Windows Update</a>. The "Firmware update driver actions" section describes the high-level process. Also relevant if deciding to <i>not</i> use Windows Update for driver distribution</td>
        </tr>
        <tr>
            <td><b>UEFI UpdateCapsule</b></td>
            <td>Limited to always-connected devices, like BIOS, chipsets etc. FW updates furthermore require a reboot. <br>
                FW updates distributed as Windows UEFI driver.</td>
            <td><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/windows-uefi-firmware-update-platform">Windows UEFI firmware update platform</a></td>
        </tr>
        <tr>
            <td><b>Component Firmware Update</b> (CFU)</td>
            <td>HID protocol for FW update (supported by Windows & Linux). <br>
                FW updates distributed as Windows CFU driver.</td>
            <td><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/">Component Firmware Update (CFU)</a>, <br>
                <a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/cfu-inf-configuration">Component Firmware Update (CFU) INF file configuration</a>, <br>
                <a href="https://github.com/microsoft/CFU">Component Firmware Update</a> </td>
        </tr>
        <tr>
            <td><b>Proprietary</b> solution</td>
            <td>Command-line tool or protocol specification for updating a given device</td>
            <td>Vendor specific</td>
        </tr>
    </tbody>
</table>

Principle: **FW updates are distributed in drivers**. It's therefore no need for _separate_ handling of FW updates.

## implementation advise for "Included in Device driver"

#### [Run From Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/run-from-driver-store)
* Include firmware binary file(s) in driver package.
* Use [`IoGetDriverDirectory`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-iogetdriverdirectory) and [`ZwOpenFile`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-zwopenfile) to load the firmware file into the driver before it's sent to the device.

#### Relevant PnP callbacks
* [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) quote: "_hardware initialization operations, including loading firmware, should take place ... in the driver's EvtDeviceD0Entry function_".
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational, such as loading firmware_".


PnP [Power-Up Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-up-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/ea4e80a1-8899-42ce-8f0c-9399af266e6a)


PnP [Power-Down and Removal Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-down-and-removal-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/c2fc8714-fea7-4d0c-abc8-0506f9c30d99)
