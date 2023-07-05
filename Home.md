This project demonstrates how to develop a filter driver with a [WMI provider](https://learn.microsoft.com/en-us/windows/win32/wmisdk/creating-wmi-providers) to expose HW diagnostics data to user-space.

**Pages:**
* [[Driver development|Driver-development]]
* [[HW identification|HW-identification]]
* [[Tail-light HID protocol|Tail-light-HID-protocol]]

### Common challenges with custom HW

| Problem | Suggested solution | Example |
|---------|--------------------|---------|
|Device does not show up in "Device Manager" | Write a **[bus driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/bus-drivers)** for discovery of the device. This will also ensure that the device gets a unique identifier that can be used for diagnostics. | [Toaster Sample Driver](https://github.com/microsoft/windows-driver-samples/tree/main/general/toaster/toastDrv) |
|Device does not expose sufficient diagnostics parameters | Either extend the existing driver or write a new **[filter driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/filter-drivers)** to expose the diagnostics parameters through WMI.| This repo  |
|         | Fallback: Write a user-space WMI provider (as COM server) for exposing the diagnostics parameters through WMI.|     |
| Device is not inherently safe and can be damaged or cause harm if exposed to deliberate SW attacks | Write a driver to intercept and filter all device communication to prevent harmful command from reaching the device | [Thermally managed devices](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/design-guide#thermally-managed-devices) for throttling of CPUs, GPUs and other HW devices to prevent overheating |