Drivers distributed through Windows Update seem to be packaged in `CAB` archives.

**DOC**: [How to download updates that include drivers and hotfixes from the Windows Update Catalog](https://learn.microsoft.com/en-us/troubleshoot/windows-client/installing-updates-features-roles/download-updates-drivers-hotfixes-windows-update-catalog#installing-drivers) - installing drivers section

Command:
```
expand <CAB FILE NAME> -F:* <DESTINATION>
```

## Example: "Logitech - Camera - 71.1.51.0"
`usb\vid_046d&pid_0876&mi_00` search: https://www.catalog.update.microsoft.com/Search.aspx?q=usb%5Cvid_046d%26pid_0876%26mi_00
