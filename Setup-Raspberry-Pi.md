Follow these steps to initially setup the device. You can choose to either use OpenFaaS or Apache OpenWhisk.

### Preparing the OS

The recommended OS for the Raspberry Pi is Ubuntu Server 20.04 LTS 64-Bit. However, 32-bit versions of Ubuntu or other distributions like Raspian are probably fine as well. Note that any form of graphical interface is optional. The general recommendation is to keep the device as light-weight as possible.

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

### Option 2: Install OpenWhisk

Instead of using `containerd` directly, OpenWhisk can work with Docker Compose. This requires an installation of Docker on the Raspberry Pi. Use the following commands to install:
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

sudo usermod -aG docker <your-user>
```

The last command is optional. It enables a user to call the Docker CLI without the need of the `sudo` keyword. A new login is required for this to work.

### Option 1.1: Docker Compose

OpenWhisk can be deployed as complete dockerized solution using docker compose.
```sh
git clone https://github.com/apache/openwhisk-devtools.git
cd openwhisk-devtools/docker-compose
make quick-start
```

### Option 2.2: Standalone

A *"Standalone"* OpenWhisk stack can be deployed by the following commands. The OpenWhisk stack itself runs in a Java process, while functions are run within Docker containers. Additional required dependencies are **Node JS** and **Java**.
```sh
git clone https://github.com/apache/openwhisk.git
cd openwhisk
./gradlew core:standalone:bootRun
```
