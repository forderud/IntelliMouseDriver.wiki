Documentation:
* [Update device firmware using Windows Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/updating-device-firmware-using-windows-update) - most of the content is also relevant if deciding to _not_ use Windows Update for driver distribution
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational, such as loading firmware_".

Recommendation:
* Add firmware update logic to [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) or [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry), depending if the firmware is persistent or not.