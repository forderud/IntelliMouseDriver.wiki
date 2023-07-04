Windows uses [Device instance ID](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/device-instance-ids) strings to identify individual HW devices. Device instance IDs are expressed as text strings in the following format `<subsystem>\<`[`device-ID`](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/device-ids)`>\<`[`instance-ID`](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/instance-ids)`>`.

## Logitech Webcam example
Device tree view of multiple USB devices of the same type (Logitech HD Webcam C525):

![image](https://github.com/forderud/IntelliMouse/assets/2671400/9eb17020-1d13-4302-b567-04193655a40c)

The "USB Composite Device" represents the physical Webcam device, whereas the child devices are virtual devices for the individual functions offered.

### Corresponding device instance IDs
Device #1:
* Composite dev: `USB\VID_046D&PID_0826\9DC49FA0`
  - Speaker: `USB\VID_046D&PID_0826&MI_00\6&1AC65CD4&0&0000`
    * Mic: `SWD\MMDEVAPI\{0.0.1.00000000}.{0F5AE081-BE5E-4B63-8153-1F0B0729AD1E}`
  - Webcam: `USB\VID_046D&PID_0826&MI_02\6&1AC65CD4&0&0002`

Device #1:
* Composite dev: `USB\VID_046D&PID_0826\03857B50`
  - Speaker: `USB\VID_046D&PID_0826&MI_00\6&D2A3B0F&0&0000`
    * Mic: `SWD\MMDEVAPI\{0.0.1.00000000}.{9F1F4B71-D3A6-492B-B152-C579479BEB04}`
  - Webcam: `USB\VID_046D&PID_0826&MI_02\6&D2A3B0F&0&0002`

Interpretation:
* `USB`: Universal Serial Bus device type (can also be `HID`, `PCI` or `SWD`)
* `VID_046D`: Vendor [Logitech inc.](https://devicehunt.com/view/type/usb/vendor/046D)
* `PID_0826`: Product [HD Webcam C525](https://devicehunt.com/view/type/usb/vendor/046D/device/0826)
* `MI_00`: Multiple Interface index (to separate speaker vs. camera function)
* `\<serial>`: [Instance ID](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/instance-ids) to distinguish devices of the same type

### HWID model
Attempt to model HWID in code:
```
enum class Category : uint8_t {Unknown, PCI, USB, HID, SWD};

struct HWID {
  Category cat = Unknown
  uint16_t Vendor = 0;  // prefixed by "VID_" to form a string
  uint16_t Product = 0; // prefixed by "PID_" to form a string
  uint8_t  Interface = 0; // TODO: Remove if there's no need to distinguish on interface level
  uint32_t Instance[4]; // joined by "&" to form a string
};
```

### Links
* PnP [Device Tree](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/device-tree) - can be viewed in "Device Manager" by switching to "Devices by connectivity" view.
* [Standard USB identifiers](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/standard-usb-identifiers) documents the `USB\VID_v(4)&PID_d(4)&MI_z(2)` identifier.
* [HIDClass Hardware IDs for Top-Level Collections](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hidclass-hardware-ids-for-top-level-collections) documents the `HID\Vid_v(4)&Pid_d(4)&MI_z(2)&Colb(2)` format.
