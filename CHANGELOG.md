# Change Log
## [Unreleased]
- Run the extension on the local UI extension host so USB devices remain available from WSL and Dev Container workspaces.
- Document how [usbipd-win 4.2.0+ policies](https://github.com/dorssel/usbipd-win/wiki/New-design%3A-policies), such as `usbipd policy add --effect allow --operation AutoBind --hardware-id 1CBE:00FD`, can avoid repeated administrator privileges when attaching matching devices.

## [0.4.0]
- Added ability to set an absolute path to usbipd.exe in extension config.
## [0.3.0]
- Added support for usbipd version 4.x.x
- UsbIPD version is checked at the start of vscode to provide backward compatibility with version 3.x.x
- Change attached criteria to be based upon ClientIPAddress being not null instead of ClientWslInstance which is gone
- Updated details when attaching/detaching to show Attached if attached, Detached if detached and nothing if not binded, attempt to attach will give user an error recommending to bind as per changes in usbipd version 4.0.0
## [0.2.0]
- Use `usbipd state` instead of `usbipd wsl list` to get the list of device
- When the usb device is physically disconnected, pressing detached will hide the button if no more device is attached
## [0.1.0]
- Initial release