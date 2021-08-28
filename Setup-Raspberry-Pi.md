# Initial Setup

Follow these steps to initially setup the device using Raspbian OS Lite and `faasd`.

## Preparing the OS

The recommended OS for the Raspberry Pi is Raspbian OS Lite. However, versions of Ubuntu for Raspberry Pi are probably fine as well. Note that any form of graphical interface is optional. The general recommendation is to keep the device as light-weight as possible.

The image can be flashed to a microSD card using the [rpi-imager](https://github.com/raspberrypi/rpi-imager) tool. The tool will automatically download the required OS and flash it directly to a selected storage device.

Before booting a Pi from the new SD Card, make sure to configure the `boot` partition. Create a file called `ssh` with no content, which will enable logging in via ssh. Additionally, create a network configuration if you plan to use a wireless connection for setup. This file should be named `wpa_supplicant.conf`. Here is an example:

```cfg
country=AT
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="<SSID>"
    psk="<PSK>"
}
```

Make sure to use a wired network connection when using the Raspberry Pi in a production environment.

Proceed by booting the new image.

### Option 1: Install OpenFaaS

Install `faasd` using the following commands:

```sh
git clone https://github.com/openfaas/faasd
cd faasd
./hack/install.sh
```

The default user for OpenFaaS is `admin`. The password can be obtained using `sudo cat /var/lib/faasd/secrets/basic-auth-password`.

OpenFaaS uses `containerd`. Make sure that there is no installation of Docker on the device. If you run into any problems, check if the system is up to date. Verify that `runc` is installed, as the `faasd` service won't run without it.

### Option 2: Install Lean OpenWhisk

Since OpenWhisk comes with a lot of general overhead, a fork of the project was developed to run on edge-devices like a Raspberry Pi. However this version has a lot of dependencies and requires more configuration than `faasd`.
Instead of using `containerd` directly, Lean OpenWhisk can work with Docker. This requires an installation of Docker on the Raspberry Pi, which can be achieved using the following commands:

```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

sudo usermod -aG docker <your-user>
```

The last command is optional. It enables a user to call the Docker CLI without the need of the `sudo` keyword. A new login is required for this to work.

The installation of Lean OpenWhisk requires Python, `pip` and Ansible. A full guide on how to set it up was written by the creators of the Lean OpenWhisk fork and can be found [here](https://medium.com/openwhisk/apache-openwhisk-meets-raspberry-pi-e346e555b56a).
