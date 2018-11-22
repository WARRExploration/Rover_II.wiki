# Install Ubuntu 18.4 on Intel NUC
Get 64-bit version Ubuntu 18.4 from [Ubuntu 18.4 releases](http://releases.ubuntu.com/18.04/) and [create bootable USB Stick](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-ubuntu) (SD-card does not work, as the BIOS of Intel does not support booting from SD-Card).


Follow install instructions:
* Use English as language but German keyboard settings
* Skip wifi settings (setup eduroam later)
* Choose minimal installation
* Choose "erase disk and install Ubuntu" (clean install)
* Select Munich as location
* Select SSD (256GB ATA SanDisk)
* Choose username: "exploration"
* Choose computername: "rover"

Update system by typing
`sudo apt update`, `sudo apt upgrade` and `sudo apt dist-upgrade`

# Setup ssh
To enable ssh connections, install openssh: `sudo apt install openssh-server`

# Setup eduroam


# Install ROS Melodic

# Setup VPN

