## What is APT?

- `apt` is Ubuntu smart package manager. The user friendly front-end that powers Ubuntu and Debian systems. 
- Read repositories list from `cat /etc/apt/sources.list` 
- Talks to remote servers to download software and all the required libraries.
- It fixes broken dependencies automatically in the background.
## Essential APT Commands

### 1. Update

It refreshes the local catalog of the available software.

```bash
apt update
```

### 2. Upgrade

This command upgrades all the installed apps to the latest versions.

```bash
apt upgrade
```

### 3. Install

This command fetches and installs software with all the dependencies.

```bash
apt install package_name
```

### 4. Remove

This command uninstalls an application cleanly.

```bash
apt remove package_name
```

### 5. Search

This command searches the repository for apps by name.

```bash
apt search package_name
```

## 6. Apt Get

`apt-get` is a command line interface for retrieval of packages and information about them from authenticated sources and for installation, upgrade and removal of packages together with their dependencies.

```bash
apt-get
```

## Challenges

### 1. Challenge

Refresh the package index and found out how many packages currently have upgrades available.

Command
```bash
sudo apt update # To refresh the package index
sudo apt list --upgradable # To check list of packages need upgrade
```

Output One
```txt
4 packages can be upgraded. Run 'apt list --upgradable' to see them.
```
Output Two
```txt
Listing... Done
libssh-4/noble-updates,noble-security 0.10.6-2ubuntu0.6 amd64 [upgradable from: 0.10.6-2ubuntu0.5]
libsystemd0/noble-updates 255.4-1ubuntu8.19 amd64 [upgradable from: 255.4-1ubuntu8.18]
libudev1/noble-updates 255.4-1ubuntu8.19 amd64 [upgradable from: 255.4-1ubuntu8.18]
tzdata/noble-updates,noble-security 2026f-0ubuntu0.24.04.1 all [upgradable from: 2026e-0ubuntu0.24.04.1]
```
### 2. Challenge

Install a tree utility and use it to visualize your home directory (2 levels deep)

```bash
sudo apt install tree
```

### 3. Challenge

Check your installed `Node.js` version, if not installed install it via `apt`

Command to check Node Version
```bash
node --v
```

Command to install node
```bash
sudo apt install nodejs
```
### 4. Challenge

Find the full file system path of the node binary

Command
```bash
which node
```

Output
```txt
/usr/bin/node
```
