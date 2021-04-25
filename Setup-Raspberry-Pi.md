Follow these steps to initially setup the device. You can choose to either use OpenFaaS or Lean Apache OpenWhisk.

### Preparing the OS

The recommended OS for the Raspberry Pi is Ubuntu Server 20.04 LTS 64-Bit. However, 32-bit versions of Ubuntu or other distributions like Raspian are probably fine as well. Note that any form of graphical interface is optional. The general recommendation is to keep the device as light-weight as possible.

If you choose to install Lean OpenWhisk, it's recommended to install Raspbian OS.

The image can be flashed to a microSD card using the [rpi-imager](https://github.com/raspberrypi/rpi-imager) tool. The tool will automatically download the required OS and flash it directly to a selected storage device. When choosing the OS, Ubuntu can be found in the section *Other general purpose OS*.

Make sure to edit the `network-config` if you are not using an ethernet connection.

Additional resources on how to set up a Raspberry Pi with Ubuntu Server can be found [here](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview).

Before proceeding, verify that the system is up-to-date.

### Option 1: Install OpenFaaS

Install `faasd` using the following commands:
```bash
git clone https://github.com/openfaas/faasd
cd faasd
./hack/install.sh
```

The default user for OpenFaaS is `admin`. The password can be obtained using `sudo cat /var/lib/faasd/secrets/basic-auth-password`.

OpenFaaS uses `containerd`. Make sure that there is no installation of Docker on the device. If you run into any problems, check if the system is up to date. Verify that `runc` is installed, as the `faasd` service won't run without it.

### Option 2: Install Lean OpenWhisk

Since OpenWhisk comes with a lot of general overhead, a fork of the project was developed to run on edge-devices like a Raspberry Pi. However this version has a lot of dependencies and requires more configuration than `faasd`.
Instead of using `containerd` directly, Lean OpenWhisk can work with Docker. This requires an installation of Docker on the Raspberry Pi, which can achieved using the following commands:
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

sudo usermod -aG docker <your-user>
```
The last command is optional. It enables a user to call the Docker CLI without the need of the `sudo` keyword. A new login is required for this to work.

The installation of Lean OpenWhisk requires Python, `pip` and Ansible. A full guide on how to set it up was written by the creators of the Lean OpenWhisk fork and can be found [here](https://medium.com/openwhisk/apache-openwhisk-meets-raspberry-pi-e346e555b56a).
