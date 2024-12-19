## HID spec
From https://www.usb.org/hid that links to [Device Class Definition for Human Interface Devices (HID)](https://www.usb.org/sites/default/files/hid1_11.pdf):  
![image](https://github.com/user-attachments/assets/7ee44324-ba19-4231-9799-e774f8d4a5a9)  
![image](https://github.com/user-attachments/assets/e122b41c-393f-4349-84f3-15bcc0905c78)

## Sample HID implementation
### HID feature report
HIDPowerDevice [GET FEATURE](https://github.com/abratchik/HIDPowerDevice/blob/master/src/HID/HID.cpp#L199) request handling:
```
if (pluggedInterface != setup.wIndex)
    return false; // incorrect interface

if (setup.bmRequestType == (REQUEST_DEVICETOHOST | REQUEST_CLASS | REQUEST_INTERFACE)) { // 0x80|0x20|0x01 =0xA1 (0b1 01 00001)
    if (setup.bRequest == HID_GET_REPORT) { // 0x01
        if(setup.wValueH == HID_REPORT_TYPE_FEATURE) { // 3
            HIDReport* current = GetFeature(setup.wValueL);
            if(current){
                if(USB_SendControl(0, &(current->id), 1)>0 &&
                   USB_SendControl(0, current->data, current->length)>0)
                    return true;
            }

            return false;
        }
        return true;
    }
    // ...
}
```
String descriptors are handled separately.

USB control transfers seem to be done through endpoint 0.

Underlying Arduino [int USB_SendControl(u8 flags, const void* d, int len)](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/USBCore.cpp#L426) impl.


### HID input reports
HIDPowerDevice [SendReport](https://github.com/abratchik/HIDPowerDevice/blob/master/src/HID/HID.cpp#L169) impl:
```
#define TRANSFER_RELEASE	0x40

int HID_::SendReport(uint16_t id, const void* data, int len)
{
    auto ret = USB_Send(HID_TX, &id, 1);
    if (ret < 0) return ret;
    auto ret2 = USB_Send(HID_TX | TRANSFER_RELEASE, data, len);
    if (ret2 < 0) return ret2;
    return ret + ret2;
}
```
`HID_TX` is the endpoint used for HID `Interrupt In`.

Underlying Arduino [int USB_Send(u8 ep, const void* d, int len)](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/USBCore.cpp#L268) impl.

Teensy core imp. (for comparison):
* [void usb_transmit(int endpoint_number, transfer_t *transfer)](https://github.com/PaulStoffregen/cores/blob/master/teensy4/usb.c#L1070)
* [usb.c "GET FEATURE"](https://github.com/PaulStoffregen/cores/blob/master/teensy4/usb.c#L654)

## Underlying USB spec
From `usb_20.pdf` in [USB 2.0 Specification](https://www.usb.org/document-library/usb-20-specification):  
![image](https://github.com/user-attachments/assets/61959b43-bd6e-4757-a12c-b4c00247f948)  
![image](https://github.com/user-attachments/assets/a378a584-a528-4d29-aaab-7d9c30d51e09)  
![image](https://github.com/user-attachments/assets/5d19d74b-b0c4-4823-8377-30f6d6c719c3)
![image](https://github.com/user-attachments/assets/ed148136-dcd3-4b9d-859b-3fc10979c352)

## Endianness cheat table
![image](https://github.com/user-attachments/assets/75594041-2451-40d0-8d9a-7a5dc671a6e4)
