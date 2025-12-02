Drivers distributed through Windows Update seem to be packaged in `CAB` archives.

**DOC**: [How to download updates that include drivers and hotfixes from the Windows Update Catalog](https://learn.microsoft.com/en-us/troubleshoot/windows-client/installing-updates-features-roles/download-updates-drivers-hotfixes-windows-update-catalog#installing-drivers) - installing drivers section

Command:
```
expand <CAB FILE NAME> -F:* <DESTINATION>
```

## Example: "Logitech - Camera - 71.1.51.0"
`usb\vid_046d&pid_0876&mi_00` search: https://www.catalog.update.microsoft.com/Search.aspx?q=usb%5Cvid_046d%26pid_0876%26mi_00

<img width="742" height="626" alt="image" src="https://github.com/user-attachments/assets/a4107374-6bd1-4964-96bb-229e3195b8f3" />

<img width="642" height="526" alt="image" src="https://github.com/user-attachments/assets/661690cf-59c5-4612-b6da-5b55c8ae51e6" />
