The driver is responsible for storing HW state (context) when entering low-power (sleep), and restoring it when resuming back to normal operation (D0).

Device driver power state expectations from [Device low-power states](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states):
* Power State **D1**: "**Drivers must save and restore** or reinitialize any **context lost by the hardware**. Typically, however, devices lose little context upon entering this state."
* Power State **D2**: "**Device drivers must save and restore** or reinitialize any **context lost by the hardware**. A typical device loses most context when it enters D2."
* Power State **D3**: "The **device driver is solely responsible for restoring device context**, typically from the most recent working configuration."

### Relevant PnP callbacks
* [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) quote: "_hardware initialization operations ... should take place ... in the driver's EvtDeviceD0Entry function_".
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational".

### PnP callback overview
PnP [Power-Up Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-up-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/ea4e80a1-8899-42ce-8f0c-9399af266e6a)


PnP [Power-Down and Removal Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-down-and-removal-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/c2fc8714-fea7-4d0c-abc8-0506f9c30d99)
