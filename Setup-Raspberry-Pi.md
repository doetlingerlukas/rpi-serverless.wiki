# Initial Setup

Follow these steps to initially setup the device using Raspbian OS Lite and `faasd`.

## Preparing the OS

The recommended OS for the Raspberry Pi is Raspbian OS Lite. Note that any form of graphical interface is optional. The general recommendation is to keep the device as light-weight as possible.

The image can be flashed to a microSD card using the [rpi-imager](https://github.com/raspberrypi/rpi-imager) tool. The tool will automatically download the required OS and flash it directly to a selected storage device.

Before booting a Pi from the new SD Card, make sure to configure the `boot` partition. Create an empty file named `ssh`, which will enable logging in via ssh. Additionally, create a network configuration if you are required to use a wireless connection. This file should be named `wpa_supplicant.conf`. Here is an example:

```cfg
country=AT
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="<SSID>"
    psk="<PSK>"
}
```

You may add multiple networks to this list by creating another `network` field with different ssid and psk. If you encounter problems whilst connecting the Pi to a wireless network, try connecting to it directly (i.e. using an ethernet connection or mouse/keyboard and a monitor) and configuring the network using `raspi-config`.

Make sure to use a wired network connection when using the Raspberry Pi in a production environment. This can increase network throughput and stability.

Proceed by booting the new image. The Pi might require an additional reboot to correctly connect to a wireless network.

### Using a different image

While it is recommended to use a version of Raspbian OS, ideally Raspbian OS Lite, you may find that other images based on Ubuntu for Raspberry Pi might also work just fine. However, those systems are not tested actively and may require additional steps during setup.

## Install OpenFaaS

Install `faasd` using the following commands:

```sh
sudo apt-get update
sudo apt upgrade

sudo apt-get install -y git iptables

git clone https://github.com/openfaas/faasd
cd faasd
./hack/install.sh
```

The default user for OpenFaaS is `admin`. The password can be obtained using `sudo cat /var/lib/faasd/secrets/basic-auth-password`.

OpenFaaS uses `containerd`. Make sure that there is no installation of Docker on the device. If you run into any problems, check if the system is up to date. Verify that `runc` is installed, as the `faasd` service won't run without it.

Try connecting to the OpenFaaS web interface on http://<address-of-your-pi>:8080/ui/. After entering the credentials, you should see the web interface of the `faasd` instance. If this is not the case, you can check the service status output with `sudo journalctl -u faasd --lines 100 -f`. This should show an error if the `faasd` service failed to start.

## Install Watchdog (optional)

To achive a better headless experience, it is recommended to install `watchdog` on the Pi. If some error was to lock up the Pi completeley, the hardware watchdog will trigger a hardware reset automatically making manual reboots unnecessary. This an **optional step and not required to run the project**.

To install and enable `watchdog` run the following commands:
```
sudo apt-get update
sudo apt-get install -y watchdog

echo "bcm2835_wdt" | sudo tee /etc/modules-load.d/bcm2835_wdt.conf

sudo tee /etc/watchdog.conf > /dev/null <<EOT
watchdog-device	= /dev/watchdog
max-load-1 = 24
EOT

sudo systemctl enable watchdog
sudo systemctl start watchdog
``` 
