This project demonstrates how to develop a filter driver with a [WMI provider](https://learn.microsoft.com/en-us/windows/win32/wmisdk/creating-wmi-providers) to expose HW diagnostics data to user-space. WMI providers can also be implemented in a user-space service, so drivers isn't the only alternative.

**Pages:**
* [[Driver development|Driver-development]]
* [[HW identification|HW-identification]]
* [[Tail-light HID protocol|Tail-light-HID-protocol]]

### Common challenges with custom HW

| Problem | Suggested solution |
|---------|--------------------|
|Device does not show up in "Device Manager" | Write a **bus driver** for discovery of the device |
|Device does not expose sufficient diagnostics parameters | Either extend the existing driver or write a new **filter driver** to expose the diagnostics parameters through WMI.|
|         | Fallback: Write a user-space WMI provider (in a Windows service or similar) for exposing the diagnostics parameters through WMI.|