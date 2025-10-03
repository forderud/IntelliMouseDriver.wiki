# Instructions
Retrieved from https://www.virtualbox.org/manual/topics/AdvancedTopics.html

## Configure VM while being powered off
From a regular command prompt:
```
set VM_NAME=Win11
set PATH=%PATH%;C:\Program Files\Oracle\VirtualBox

VBoxManage.exe showvminfo %VM_NAME%
:: VBoxManage.exe modifyvm %VM_NAME% --paravirt-debug ""
VBoxManage.exe modifyvm %VM_NAME% --paravirt-debug "enabled=1"
VBoxManage.exe modifynvram  %VM_NAME% secureboot --disable
```

You can also disable "Secure Boot" from the VirtualBox GUI:  
![image](https://github.com/user-attachments/assets/e333911f-dff3-4292-bdf5-6d0fc04f29e4)  

**WARNING**: Secure boot changes appear to be reset when restoring VM state. I've registered [How to persistently disable secure boot?](https://forums.virtualbox.org/viewtopic.php?t=113448&sid=655dcfca43ccb156c986abd804f80d35) on the issue.

Then reboot.

### Restore a snapshot, disable secure boot & start
Script for automating snapshot restore, disable secure boot & VM start:
```
set VM_NAME=Win11
set PATH=%PATH%;C:\Program Files\Oracle\VirtualBox

VBoxManage snapshot %VM_NAME% restore "Some snapshot"
VBoxManage.exe modifynvram  %VM_NAME% secureboot --disable
VBoxManage.exe startvm %VM_NAME%
```


## VM configuration while running
From an admin command prompt within the VM:
```
bcdedit /dbgsettings net hostip:5.5.5.5 port:50000 key:1.2.3.4
bcdedit /set debug on
bcdedit /set testsigning on
```

## WinDBG connection from host
![Image](https://github.com/user-attachments/assets/bbd1ae49-fc41-4422-aba3-a4fea6f684b4)


### Enable driver debug logging
Either, break WinDBG execution and send the following command to enable display of debug messages: **kd>**
```
ed nt!Kd_IHVDRIVER_Mask 0xffffffff
```

Or, merge the following `IHVDRIVER-debugging.reg` file on the target machine:
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Debug Print Filter]
"IHVDRIVER"=dword:ffffffff
```