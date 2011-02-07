## Create a new VMware VM

* 1024 MB RAM (will reduce to 256MB once the auto-partitioner has run)
* 250 GB Hard Disk file (it's sparse, so give us room for log files and DB files)

## Install debian-500-i386-netinst.iso

* English
* United States
* American English
* Hostname: myapp
* Domain name: mydomain.com
* Time Zone: Central
* Guided - use entire disk
* SCSI1
* All files in one partition
* root password: pass (You'll want to change this later.)
* nonadmin account: wolf
* wolf password: pass
* Mirror country: United States
* Archive mirror: debian.uchicago.edu
* Empty HTTP Proxy
* Opt-in to package usage survey
* Disable all software (Desktop environment and Standard system)
* Install GRUB to the Master Boot Record
* Allow restart
* Shutdown, reduce RAM back to 256MB
* Start-up

## Login

User: root  
Password: pass

(You'll want to change this later.)

## Install etckeeper

	apt-get install etckeeper
	etckeeper init
	etckeeper commit 'initial commit'

## Remove nonadmin user

You can add your own users later.

	userdel --remove wolf

## Strengthen your root password

	passwd

## Install ssh

	apt-get install ssh

*Now would be a good time to switch from typing directly into the VM's window to ssh-via-Terminal.app so you can leverage copy & pasting for commands. Use `ifconfig eth0` to discover your VM's IP address.*

## (Optional) Install lsof

	apt-get install lsof

## (Optional) Install ntp

	apt-get install ntp

TODO fix so this actually works

## (Optional) Install munin

	apt-get install munin munin-node

*Reports will be at http://server/munin after a while -- the cron job needs to run first.*

## DHCP -> Static Address

*Best do this connected directly to the VMware window since any ssh connections will be terminated.*

	ifdown eth0
	pico /etc/network/interfaces
<pre>
 	# This file describes the network interfaces available on your system
 	# and how to activate them. For more information, see interfaces(5).
 
 	# The loopback network interface
 	auto lo
 	iface lo inet loopback
 
 	# The primary network interface
 	allow-hotplug eth0
-	iface eth0 inet dhcp
+	#iface eth0 inet dhcp
+	iface eth0 inet static
+		address 12.34.56.78
+		netmask 255.255.255.0
+		gateway 12.34.56.71
</pre>
	ifup eth0
	etckeeper commit 'change to static IP address'