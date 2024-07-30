This guide provides step-by-step instructions on how to create a bootable Windows USB drive using Ubuntu. The tool used for this process is **WoeUSB**, which allows you to easily write Windows ISO files to USB drives.

## Prerequisites

- A Debian-based Linux operating system (Ubuntu or derivatives are recommended)
- A Windows ISO file (e.g., Windows 11)
- A USB drive (ensure that you back up any important data as this process will erase the drive)

## Installation Steps

### 1. Add the WoeUSB Repository

To install WoeUSB, first, you need to add the repository maintained by Tom's Hardware. Open your terminal and run the following command:

```
sudo add-apt-repository ppa:tomtomtom/woeusb -y
```

### 2. Install WoeUSB
After adding the repository, you can install WoeUSB using the following command:
```
sudo apt update
sudo apt install woeusb
```

### 3. Create the Bootable USB Drive

With WoeUSB installed, you can now create your bootable USB drive. 
`sudo woeusb --device [PATH_TO_WIN11_ISO] [USB_DEVICE]`
Replace [PATH_TO_WIN11_ISO] with the path to your Windows ISO file and [USB_DEVICE] with the identifier for your USB drive (e.g., /dev/sdb).

**Example:**
```
sudo woeusb --device ./Win11_23H2_EnglishInternational_x64v2.iso /dev/sdb
```

_Note: Make sure to replace /dev/sdb with the correct device path of your USB drive. You can find USB device by running lsblk in the terminal._
_Important Notes_

**    Data Loss: This process will erase all data on the USB drive. Make sure to back up any important files before proceeding.**
    **USB Drive Format: Ensure that your USB drive is formatted properly (FAT32 is generally recommended for Windows installations).**
    **Run as Root: You may need to run the commands as a superuser, so use sudo where necessary.**

### Troubleshooting

If you encounter any issues during installation or while creating the bootable USB, consider checking:

*     The WoeUSB GitHub repository for updates or issues.
*     Your USB device permissions.
*     That you are using the correct paths for the ISO and USB device.

### Acknowledgements

    * Tom's Hardware for providing the WoeUSB repository.
*     The WoeUSB development team for maintaining the tool.
