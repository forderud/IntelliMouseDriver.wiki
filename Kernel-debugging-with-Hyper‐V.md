**RECOMMENDATION**: It's preferable to instead use VirtualBox for testing of USB drivers, since it supports USB device forwarding from the host.

[Setting Up Kernel-Mode Debugging of a Virtual Machine Manually using a Virtual COM Port](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/attaching-to-a-virtual-machine--kernel-mode-)

## Preparation on _host_ machine
```
Set-VMComport -VMName <VMName> -Number 1 -Path \\.\pipe\VMKernelDbg
Get-VMComport -VMName <VMName>
```

## Preparation on _target_ machine
```
bcdedit /debug on
bcdedit /dbgsettings serial debugport:1
bcdedit /set testsigning on
```
Then reboot.

## Debugging
Connect with WinDbg using COM named pipe `\\.\pipe\VMKernelDbg`
