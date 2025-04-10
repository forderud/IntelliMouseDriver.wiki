### Prerequisites
Start by reading the [[Driver testing|Driver-testing]] page to get an introduction to driver testing.

### TailLight driver
The `MouseMirror` driver will install itself on top of the existing "Microsoft Pro Intellimouse ..." device with HWID `HID\VID_045E&PID_082A&MI_00&Col01` (can be modified to fit other mouse models). The `TailLight` driver will install itself on top of the existing "HID-compliant vendor-defined device" device with HWID `HID\VID_045E&PID_082A&MI_01&Col05`.

Device tree _before_ installing the drivers:  
![image](https://github.com/forderud/IntelliMouseDriver/assets/2671400/1c30be44-48c8-4ade-9d99-ec987fa6450f)  

Device tree _after_ installing the drivers:  
![image](https://github.com/forderud/IntelliMouseDriver/assets/2671400/b77e7a32-a326-48ea-b39f-b9689e214e07)  
![image](https://github.com/forderud/IntelliMouseDriver/assets/2671400/1db2a370-4bfb-404f-95c3-07ee69a0d87d)  

**Device Stack** for the TailLight filter driver:  
![image](https://github.com/user-attachments/assets/5cbaf8fc-6339-4bd7-9dfb-b80633df33f8)


### Driver testing (VirtualMouse)
Start `MouseMove.exe` and use the keyboard arrow keys to request the virtual mouse device to generate mouse cursor move events.

### Driver testing (WMI providers)
Example output when running the WMI test scripts:
```
>powershell -file MouseMirror.ps1
IntelliMouse device:
  InstanceName: HID\VID_045E&PID_082A&MI_00&Col01\7&bb7cab7&0&0000_0
  Active: True
  Flipping: LeftRight=False, UpDown=False
Enabling flipping of mouse movement...
Storing changes...
```

```
>powershell -file TailLight.ps1
IntelliMouse device:
  InstanceName: HID\VID_045E&PID_082A&MI_01&Col05\7&181f730b&0&0004_0
  Active: True
  Color: 0
  Changing color to ff0000
Storing changes...
```

### Driver testing (safety control)
From the Microsoft Mouse & Keyboard Center, try to change the tail-light to `white`:
![MouseKeyboardCenter](https://github.com/forderud/IntelliMouseDriver/assets/2671400/44a22e42-c732-451e-9982-4178bb35ce70)

Observe that the tail-light instead becomes `red` and the following error is added to the Windows Event "System" log:
![EventViewer](https://github.com/forderud/IntelliMouseDriver/assets/2671400/ba2bc6ce-e9be-43ec-a3ed-0570220fff86)
![image](https://github.com/forderud/IntelliMouseDriver/assets/2671400/63c1c562-5e48-4b7d-9a18-4c3b96e3c444)
