# External Monitors Issue with USB-C Dock

## Problem Description

I encountered an issue where external monitors were not working on a Thinkpad laptop when connected via a Lenovo USB-C Hybrid Dock. The laptop was able to detect the network card and USB peripherals connected to the dock, but the monitors were not being recognized.

## The Solution
I found a software created by a company named Synaptics. Their DisplayLink software allows the computer to send video signals to multiple monitors using USB or wireless technology by converting and managing the video data in a way that can be transmitted through these connections. 

## Installation

## Installation
DisplayLink for Ubuntu is distributed in two ways:

1. **From Synaptics APT repository**: This method allows for automatic updates like the rest of your system.
2. **Standalone installer**: A manual download and install, see: https://www.synaptics.com/products/displaylink-graphics/downloads/ubuntu

#### Synaptics APT Repository

To add the repository to your APT sources, download the "Synaptics APT Repository" package and follow the steps below to install the DisplayLink driver. **Note:** Uninstall the standalone driver version before switching to the APT method.


# Install the Synaptics repository keyring package
`sudo apt install ./Downloads/synaptics-repository-keyring.deb`

# Update your APT cache
`sudo apt update`

# Proceed with the installation of the DisplayLink driver
`sudo apt install displaylink-driver`
