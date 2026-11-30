# Brave Origins on Linux

You can install Brave Origin on Linux using your distribution's native package manager from the Official Brave Origin Guide.

## Method 1: Official APT Repository (Recommended)

Open your terminal (Ctrl+Alt+T) and execute the following sequential commands to add the official repository, verify the GPG key, and install the package:

1. Install the curl package if it is not already present:

``` bash
sudo apt install curl
```

2. Download and save the official Brave GPG keyring:

``` bash
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
```

3. Add the Brave repository source configuration to your system:

``` bash
sudo curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources
```

4. Update your local package index:

``` bash
sudo apt update
```

5. Install Brave Origin:

``` bash
sudo apt install brave-origin
```

## Method 2: One-Command Installation Script

Alternatively, Brave provides a universal shell script that detects your distribution parameters automatically:

1. Run the curl installer script piped into sh with the origin flavor flag:

``` bash
curl -fsS https://dl.brave.com/install.sh | FLAVOR=origin sh
```

### Post-Installation Note

When you launch Brave Origin on Linux Mint for the first time, you will see a prompt regarding account activation. As a Linux user, you can click the Proceed with Origin for free on Linux button to bypass the standard paid licensing tier entirely
