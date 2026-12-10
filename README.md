# Jestor desktop app

Where to get the [Jestor](https://www.jestor.com) desktop app:

- **macOS**: install it from the [App Store](https://apps.apple.com/app/jestor/id1551731294)
- **Windows**: install it from the [Microsoft Store](https://apps.microsoft.com/detail/9pl0tzdhj5v0)
- **Linux**: follow the instructions below

## Install on Debian and Ubuntu

Run these two commands in a terminal. They download the latest version and install it:

```sh
wget "https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-$(dpkg --print-architecture).deb"
sudo apt install "./jestor-$(dpkg --print-architecture).deb"
```

Jestor is then in the applications menu.

To install without a terminal, download the file and open it with the software installer of your system:

- [jestor-amd64.deb](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-amd64.deb) for Intel and AMD computers (most of them)
- [jestor-arm64.deb](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-arm64.deb) for ARM computers

## Install on other distributions

Jestor comes as an AppImage: one file that runs without being installed. Download it, allow it to run and open it:

```sh
wget https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-x86_64.AppImage
chmod +x jestor-x86_64.AppImage
./jestor-x86_64.AppImage
```

On ARM computers, use `jestor-arm64.AppImage` in those commands. The files can also be downloaded here:

- [jestor-x86_64.AppImage](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-x86_64.AppImage) for Intel and AMD computers (most of them)
- [jestor-arm64.AppImage](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases/latest/download/jestor-arm64.AppImage) for ARM computers

Keep the file where you want the app to stay: Jestor runs from it.

The AppImage does not start on Ubuntu 24.04 or later, which blocks the browser sandbox of apps that are not installed. Use the `.deb` there.

## Updates on Linux

Jestor looks for new versions by itself, downloads them and asks you to restart to finish the update. You can also look for one in **Help > Check for Updates…**

Updating the version installed from the `.deb` asks for your password, like installing it did.

## All versions

Every version is in the [releases](https://github.com/Jestor-Tecnologia/desktop-app-releases/releases) of this repository.
