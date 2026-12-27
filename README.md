# Snakeditor releases

Builds of Snakeditor, a programmer's editor in Rust and Python. Get them from the
[releases page](https://github.com/jherskovic/snakeditor-releases/releases). The source is not in this repository.

## macOS

The disk image is signed and notarized. The app updates itself from
https://jherskovic.github.io/snakeditor-releases/appcast.xml

## Linux

Debian, Ubuntu and their relatives:

```sh
sudo apt install curl
B=https://raw.githubusercontent.com/jherskovic/snakeditor-releases/packages
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/snakeditor.asc $B/snakeditor.asc
sudo curl -fsSLo /etc/apt/sources.list.d/snakeditor.sources $B/snakeditor.sources
sudo apt update && sudo apt install snakeditor
```

Fedora, RHEL and their relatives:

```sh
B=https://raw.githubusercontent.com/jherskovic/snakeditor-releases/packages
sudo curl -fsSLo /etc/yum.repos.d/snakeditor.repo $B/snakeditor.repo
sudo dnf install snakeditor
```

openSUSE:

```sh
B=https://raw.githubusercontent.com/jherskovic/snakeditor-releases/packages
sudo rpm --import $B/snakeditor.asc
sudo zypper addrepo -f $B/snakeditor.repo
sudo zypper install snakeditor
```

The repositories are the branch [packages](https://github.com/jherskovic/snakeditor-releases/tree/packages), read as raw
files. The signing key is `FFFE 8256 014A 73C4 1C25 3B0C 1F0C E11C C6FF 0682`.

The releases also have an AppImage, a Flatpak file and a plain archive for x86_64 and arm64. The Flatpak runs outside
its sandbox, to reach your shell and tools.
