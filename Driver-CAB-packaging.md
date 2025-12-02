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


The driver CAB file archive is signed by "Microsoft Windows Hardware Compatibility Publisher":  
<img width="405" height="509" alt="image" src="https://github.com/user-attachments/assets/7ae1c399-e9a7-4494-bee1-972687963a34" />

.. and contains the regular INF, SYS/EXE and CAT files:  
<img width="936" height="247" alt="image" src="https://github.com/user-attachments/assets/fe980f2d-dd66-45bd-9133-4d923de3f03d" />
