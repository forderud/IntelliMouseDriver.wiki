## Firmware (FW) update methods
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
            <td><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/install/updating-device-firmware-using-windows-update">Update device firmware using Windows Update</a></td>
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
            <td><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/">Component Firmware Update (CFU)</a>,
                <a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/cfu-inf-configuration">Component Firmware Update (CFU) INF file configuration</a>,
                <a href="https://github.com/microsoft/CFU">Component Firmware Update</a> </td>
        </tr>
        <tr>
            <td><b>Proprietary</b> solution</td>
            <td>Command-line tool or protocol specification for updating a given device</td>
            <td>Vendor specific</td>
        </tr>
    </tbody>
</table>

Principle: **FW updates are distributed as drivers** -> No need for separate handling of FW updates.

## Documentation
* [Update device firmware using Windows Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/updating-device-firmware-using-windows-update): The "Firmware update driver actions" section describes the high-level process. Most of the article is also relevant if deciding to _not_ use Windows Update for driver distribution
* [Run From Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/run-from-driver-store): Documents that [`IoGetDriverDirectory`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-iogetdriverdirectory) can be used to identify the driver's installation folder. Use this together with [`ZwOpenFile`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-zwopenfile) to load firmware binaries into the driver.
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational, such as loading firmware_".
* [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) quote: "_hardware initialization operations, including loading firmware, should take place ... in the driver's EvtDeviceD0Entry function_".

Note:
* Add firmware _update_ logic to `EvtDevicePrepareHardware` or `EvtDeviceD0Entry`, depending if the firmware is stored in persistent memory or not.