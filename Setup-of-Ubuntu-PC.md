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
add the file `/etc/wpa_supplicant/wpa_supplicant.conf`
<pre>
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
	ssid="eduroam"
	key_mgmt=WPA-EAP
	eap=PEAP
	ca_cert="/etc/ssl/certs/Deutsche_Telekom_Root_CA_2.pem" # muss zum Radius-Real bzw. Radius-Server passen
	phase2="auth=MSCHAPV2"
	identity="<b>xxXXxxx</b>@eduroam.mwn.de" # eduroam.mwn.de ggf. durch das passende Radius-Realm ersetzen
	domain_suffix_match="radius.lrz.de" # die Option ist nur bei neueren wpa_supplicant-Versionen verfügbar, muss zum Radius-Realm bzw. Radius-Server passen 
	subject_match="radius.lrz.de" # für ältere Versionen, ist schwächer als domain_suffix_match, muss zum Radius-Realm bzw. Radius-Server passen
	#anonymous_identity="anonymous@mwn.de" # bzw. anonymous@heimat-uni-realm
	
	# alternativ einen Passwort-Hash erstellen: https://wlan.lrz.de/cgi-bin/nt-password-hash.py 
	password=hash:<b>YYYYYYYYYYYYYYYYYYYYY</b>
}
</pre>
replace the X with the lrz username and the Y with the hash of the password.
You can look up those information on our private warr wiki.

# Setup VPN

# Install ROS Melodic
Simply follow the instructions at [Install ROS Melodic on Ubunutu](http://wiki.ros.org/melodic/Installation/Ubuntu)  
Afterwards, install the catkin-tools package using this guide [Install Catkin-Tools](https://catkin-tools.readthedocs.io/en/latest/installing.html)

# Further packages
## tmuxinator
`sudo apt install tmuxinator`


