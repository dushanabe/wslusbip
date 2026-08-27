# USBIP Connect README
`USBIP Connect` extenstion allows user to connect to embedded systems developper to easily attached and dettached `USB`, `serial`, `JTAG` devices from Windows to WSL.

## Features
- Allows user to quickly attach and detach USB devices such as the ESP32S3 devkitC via a click of a status bar button 

### Attach
![attach_button](images/attach.png)
> Click button to show a list of USB devices connected to Windows

![attach_list](images/attach_list.png)
> Select desired device from list

### Detach
![detach_button](images/detach.png)
> The detach button only shows up when devices are attached. When a single device is attached clicking the detach button detaches the device. If multiple devices have been attached, the user can select specific device to detach.

![detach_list](images/detach_list.png)


## Required tools
1. WSL Distro On Windows
2. [usbipd-win](https://github.com/dorssel/usbipd-win/releases)

### WSL Distro on Windows
This extension runs in VS Code's local extension host on Windows so that it can invoke `usbipd.exe` on the Windows host. It continues to run locally when the active workspace is opened in WSL or in a Dev Container; it does not need to be installed in the container.

After installing or updating the extension, reload any already-open remote window so VS Code can apply the extension host placement.

### usbipd-win
To access local Windows `USB`, `serial`, and `JTAG` devices, follow the [usbipd-win installation instructions](https://github.com/dorssel/usbipd-win) to install usbipd on your Windows host.

## Known Issues
The first time a device is connect, an admin level terminal needs to be used to attach the device.

