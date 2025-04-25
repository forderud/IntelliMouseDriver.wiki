Documentation:
* [Update device firmware using Windows Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/updating-device-firmware-using-windows-update) - most of the content is also relevant if deciding to _not_ use Windows Update for driver distribution
* [Run From Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/run-from-driver-store): Documents that [`IoGetDriverDirectory`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-iogetdriverdirectory) can be used to identify the driver's installation folder.
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational, such as loading firmware_".
* [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) quote: "_hardware initialization operations, including loading firmware, should take place ... in the driver's EvtDeviceD0Entry function_".

Note:
* Add firmware _update_ logic to `EvtDevicePrepareHardware` or `EvtDeviceD0Entry`, depending if the firmware is stored in persistent memory or not.