Follow these steps to initially setup the device. You can choose to either use OpenFaaS or Apache OpenWhisk.

### Preparing the OS

The recommended OS for the Raspberry Pi is Ubuntu Server 20.04 LTS. The image can be flashed to a microSD card using the [rpi-imager](https://github.com/raspberrypi/rpi-imager) tool. The tool will automatically download the required OS and flash it directly to a selected storage device. When choosing the OS, Ubuntu can be found in the section *Other general purpose OS*.

Make sure to edit the `network-config` if you are not using an ethernet connection.

Additional resources on how to set up a Raspberry Pi with Ubuntu Server can be found [here](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview).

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
