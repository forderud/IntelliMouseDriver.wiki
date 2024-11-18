## HID protocol description
### Tail-light update
Steps to update the tail-light:
* Connect to mouse HID device with `Usage=0212` and `UsagePage=FF07`.
* Send a *feature report* with `ByteLength=73` with the following header:
```
FeatureReport[0] = 0x24; // ReportID 36
FeatureReport[1] = 0xB2; // magic value
FeatureReport[2] = 0x03; // magic value
FeatureReport[3] = red;
FeatureReport[4] = green;
FeatureReport[5] = blue;
```

### Other package types
Observed set feature-report packages of unknown type:
* `{0x24, 0x82, 0x00, 0x00, L"D\VID_045E&PID_00F9&MI_01&COL01", 0x00..., 0x07}`
* `{0x24, 0x89, 0x01, 0x03, 0xf7, 0x07, ..}`
* `{0x24, 0x97, 0x00, 0x00, 0x08, ..}`
* ...

## HID report descriptor
Approximate HID report descriptor for Pro IntelliMouse, obtained using [win-hid-dump](https://github.com/todbot/win-hid-dump)
```
045E:082A: Microsoft - HID KEYBOARD DEVICE
PATH:\\?\hid#vid_045e&pid_082a&mi_01&col05#7&655e630&0&0004#{4d1e55b2-f16f-11cf-88cb-001111000030}

0x06, 0x07, 0xFF,  // Usage Page (Vendor Defined 0xFF07)
0x0A, 0x12, 0x02,  // Usage (0x0212)
0xA1, 0x01,        // Collection (Application)

0x85, 0x27,        //   Report ID (39)
0x09, 0x02,        //   Usage (0x02)
0x15, 0x00,        //   Logical Minimum (0)
0x25, 0xFF,        //   Logical Maximum (-1)
0x35, 0x00,        //   Physical Minimum (0)
0x45, 0x00,        //   Physical Maximum (0)
0x65, 0x00,        //   Unit (None)
0x55, 0x00,        //   Unit Exponent (0)
0x75, 0x08,        //   Report Size (8)
0x95, 0x28,        //   Report Count (40)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)

0x85, 0x04,        //   Report ID (4)
0x09, 0x03,        //   Usage (0x03)
0x95, 0x08,        //   Report Count (8)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x25, 0x01,        //   Logical Maximum (1)
0x45, 0x01,        //   Physical Maximum (1)
0x75, 0x01,        //   Report Size (1)
0x96, 0x00, 0x01,  //   Report Count (256)
0x81, 0x03,        //   Input (Const,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)

0x85, 0x24,        //   Report ID (36)
0x09, 0x01,        //   Usage (0x01)
0x25, 0xFF,        //   Logical Maximum (-1)
0x45, 0x00,        //   Physical Maximum (0)
0x75, 0x08,        //   Report Size (8)
0x95, 0x48,        //   Report Count (72)
0xB1, 0x02,        //   Feature (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position,Non-volatile)

0xC1, 0x00,        // End Collection
// 65 bytes
```

As you can see above, the device exposes 2 INPUT reports and 1 FEATURE report. Report ID 36 consist of 72 bytes with values 0-255. This unfortunately says nothing on how to interpret these bytes.

## How to reverse-engineer the protocol
It's possible to reverse-engineer the IntelliMouse USB HID protocol by installing [USBPcap](https://desowin.org/usbpcap/) and [Wireshark](https://www.wireshark.org/).

Steps:
1. Open Wireshark with USBPcap plugin.
2. Open "Microsoft Mouse and Keyboard Center" app.
3. Change tail-light color.
4. Observe `USBHID` `SET_REPORT Request` packages with `ReportID=36` and `ReportType=Feature` that adhere to the format described above. 

![image](https://github.com/forderud/IntelliMouse/assets/2671400/e1b0991e-929f-4f2d-b7ca-c916936d5cdf)

The feature report also contains a number of other non-zero bytes. I don't know if they carry a meaning or are just uninitialized memory.

It's possible to filter the packages by entering e.g. `usbhid.setup.ReportType==3` as display filter in WireShark.