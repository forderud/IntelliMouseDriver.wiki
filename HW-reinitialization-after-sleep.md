The driver is responsible for storing HW state (context) when entering low-power (sleep), and restoring it when resuming back to normal operation (D0).

Doc: [Device low-power states](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-sleeping-states)

#### Relevant PnP callbacks
* [`EvtDevicePrepareHardware`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_prepare_hardware) quote: "_hardware initialization operations ... should take place ... in the driver's EvtDeviceD0Entry function_".
* [`EvtDeviceD0Entry`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfdevice/nc-wdfdevice-evt_wdf_device_d0_entry) quote: "_function must perform any operations that are needed to make the device fully operational".


PnP [Power-Up Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-up-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/ea4e80a1-8899-42ce-8f0c-9399af266e6a)


PnP [Power-Down and Removal Sequence for a Function or Filter Driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-down-and-removal-sequence-for-a-function-or-filter-driver):  
![image](https://github.com/user-attachments/assets/c2fc8714-fea7-4d0c-abc8-0506f9c30d99)
