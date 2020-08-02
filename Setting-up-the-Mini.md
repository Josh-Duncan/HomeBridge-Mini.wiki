# Get Ubuntu Installed
1. Install Ubuntu 16.04.  SSH Server is the only non default option that I installed.

     ![Ubuntu 16.04](https://raw.githubusercontent.com/wiki/Josh-Duncan/HomeBridge-Mini/images/setup-Ubuntu-16.png)
1. Update Ubuntu to 18.04

   1. Apply the updates
     ```
     sudo apt update && sudo apt dist-upgrade && sudo apt autoremove
     ```
   1. I reboot for good measure _(this is what happens when you're raised with Microsoft)_
     
   1. Upgrade the OS
     ```
     sudo do-release-upgrade
     ```
     ![Ubuntu 18.04](https://raw.githubusercontent.com/wiki/Josh-Duncan/HomeBridge-Mini/images/setup-Ubuntu-18.png)

1. Update Ubuntu to 20.04
     ```
     sudo do-release-upgrade -d
     ```
     ![Ubuntu 18.04](https://raw.githubusercontent.com/wiki/Josh-Duncan/HomeBridge-Mini/images/setup-Ubuntu-18.png)

# Configure the OS
Set the Mac Mini so that it will restart on a power failure.  
> Thanks to [Dioxaz's workshop](http://dioxaz.free.fr/?p=320) for this solution, and explaining how to solve the problem for other models if this doesn't work.


1. Create and update the rc.local file

     ```
     sudo nano /etc/rc.local
     ```

2. Paste the following

     ```
     #!/bin/sh -e
     #
     # rc.local
     #
     # This script is executed at the end of each multiuser runlevel.
     # Make sure that the script will "exit 0" on success or any other
     # value on error.
     #
     # In order to enable or disable this script just change the execution
     # bits.
     #
     # By default this script does nothing.

     setpci -s 0:03.0 0x7b.b=20
     exit 0
     ```

1. Set the command
     ```
     sudo setpci -s 0:03.0 0x7b.b=20
     ```
1. Restart to test

# Install HomeBridge

## The Prerequisites
1. Install [Node.js](https://www.w3schools.com/nodejs/nodejs_intro.asp)
   ```
   sudo apt install nodejs
   ```

1. Install [Node Package Manager](https://www.freecodecamp.org/news/what-is-npm-a-node-package-manager-tutorial-for-beginners/)
   ```
   sudo apt-get install npm 
   ```

## HomeBridge
1. Install the HomeBridge application
     ```
     sudo npm install -g --unsafe-perm homebridge
     ```
2. Test execution
     ```
     homebridge
     ```

     ![Ubuntu 18.04](https://raw.githubusercontent.com/wiki/Josh-Duncan/HomeBridge-Mini/images/setup-homebridge01.png)

1. Install [HomeBridge config UI](https://github.com/oznu/homebridge-config-ui-x/)
     ```
     sudo npm install -g --unsafe-perm homebridge-config-ui-x
     ```
1. Set Homebridge to auto start
     ```
     sudo hb-service install
     ```

1. Configure the config.json file
     ```
     sudo nano ~/.homebridge/config.json
     ```

     ```
     {
     	"bridge": {
     		"name": "Homebridge",
     		"username": "CC:22:3D:E3:CE:30",
     		"manufacturer": "homebridge.io",
     		"model": "homebridge",
     		"port": 51826,
     		"pin": "031-45-154"
     	},
     	"description": "This is an example configuration file with one fake accessory and one fake platform. You can use this as a template for creating your own configuration file containing devices you actually own.",
     	"ports": {
     		"start": 52100,
     		"end": 52150,
     		"comment": "This section is used to control the range of ports that separate accessory (like camera or television) should be bind to."
     	},
     	"platforms": [{
     		"platform": "config",
     		"name": "Config",
     		"port": 8080,
     		"log": {
			"method": "file",
			"path": "/var/log/homebridge.log"
		},
     		"service": "homebridge"
     	}]
     }
     ```

1. Set HomeBridge to start automatically
```

```
```

```
```

```
