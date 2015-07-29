# Flash Image
Description for Linux (works also for a virtual machine)

## Requirements
* Firefly RK3288 development board
* Image file
* Host PC
* Micro USB OTG Cable

## Connect device
1. Keep device power on.
2. Use micro USB OTG cable to connect host and device together.
3. Press and hold RECOVERY key.
4. Shortly press RESET key.
5. After around two seconds, release RECOVERY key.

You should see now a new USB-Device: Unknown device 2207:320A

## Flash image using upgrade_tool
Download [Linux_UpgradeTool](https://drive.google.com/folderview?id=0B7HO8lbGgAqAfllPeEtFTjdCMU9iZUhJZC1RTGFHNHlFU3RWSXlNZGlIT1daTlFqSFp3akU&usp=drive_web), and install it to host filesystem:

### Installation
`tar xf Linux_UpgradeTool_v1.2.tar.gz`    
`cd Linux_UpgradeTool_v1.2`     
`sudo mv upgrade_tool /usr/local/bin`    
`sudo chown root:root /usr/local/bin/upgrade_tool`    

###Flash update.img:
`sudo upgrade_tool uf update.img``

###Flash partition images:
`sudo upgrade_tool di -b /path/to/boot.img`    
`sudo upgrade_tool di -k /path/to/kernel.img`    
`sudo upgrade_tool di -s /path/to/system.img`     
`sudo upgrade_tool di -r /path/to/recovery.img`     
`sudo upgrade_tool di -m /path/to/misc.img`    
`sudo upgrade_tool di resource /path/to/resource.img`      
`sudo upgrade_tool di -p paramater   # flash parameter`      
`sudo upgrade_tool ul bootloader.bin # flash bootloader`

# Backup Image
description is following soon....