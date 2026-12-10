# Jestor desktop app

Releases of the [Jestor](https://www.jestor.com) desktop app.

This repository only holds the release files. On macOS and Windows, install Jestor from the Mac App Store or the Microsoft Store.

## Linux

Download the file for your system from the [latest release](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest):

| System                          | File                               |
| ------------------------------- | ---------------------------------- |
| Debian, Ubuntu (Intel/AMD)      | `jestor-<version>-amd64.deb`       |
| Debian, Ubuntu (ARM)            | `jestor-<version>-arm64.deb`       |
| Other distributions (Intel/AMD) | `jestor-<version>-x86_64.AppImage` |
| Other distributions (ARM)       | `jestor-<version>-arm64.AppImage`  |

### .deb

```sh
sudo apt install ./jestor-<version>-amd64.deb
```

### AppImage

```sh
chmod +x jestor-<version>-x86_64.AppImage
./jestor-<version>-x86_64.AppImage
```

The AppImage does not start on Ubuntu 24.04 or later, which blocks the browser sandbox of apps that are not installed. Use the `.deb` there.

### Updates

The app looks for new versions by itself, downloads them and asks you to restart to finish the update. You can also look for one in **Help > Check for Updates…**

Installing an update of the `.deb` asks for your password, like installing it did.
