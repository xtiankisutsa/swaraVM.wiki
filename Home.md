# SwaraVM Wiki

## Tool list
SwaraVM has a wide variety of pre-installed tools and utilities. Catering to network traffic analysis, reverse engineering, mobile pentesting and web security. Of course we can never be able to install all the tools we come across but have indeed installed most of popular and commonly used ones. Let us know the ones we’ve missed and we will strive to include them in the next release. 

## Requirements
### SwaraVM for Android
* Linux. Mac or Windows host
* At least 2 CPU cores (the more the better)
* RAM 4GB recommended (the more the better i.e. 8GB when running traffic analysis)
* 50 GB free disk space (will grow depending on analysis)
* Virtualbox 5.2+ 

## Download (Pre-Alpha Release)
### SwaraVM for Android
* Virtual Disk Image Format (VDI) -> Download [here](https://drive.google.com/drive/u/1/folders/1kDO-9FgIzEiPjZiQF1HLnr9SF45o0fQc)
* Open Virtualization Format (OVA) v1.0 -> Download [here](https://drive.google.com/open?id=1dkAH9UdRVajh-orNK_9Px8o-2KMUnv8x)
* Open Virtualization Format (OVA) v2.0 -> Download [here](https://drive.google.com/open?id=1DteRMsyyKHoj3ZngFMsXoYlGVkwWYmyP)
* Open Virtualization Format (OVF) v1.0 -> Download [here](https://drive.google.com/drive/folders/1t19T9G6mCRtE9Pf1Ou2N7Jecug_t2MEl?usp=sharing)
* Open Virtualization Format (OVF) v2.0 -> Download [here](https://drive.google.com/open?id=1BytnKCKITv2FUNa5iZUUTlgoVPlK4tgM)

### SwaraVM for iOS
* **Coming soon**

## Installation
After installing virtualbox and downloading the respective OVA or OVF files, simply extract them and proceed to import it into Virtualbox using the Import Appliance utility under the File menu item on virtualbox. 

If you downloaded the VDI file, you only need to extract the file, go into the extracted folder and double click on the swaraVM virtual machine definition file not the VDI file. This should open the VM directly on virtualbox. The alternative is to select the file, then open with virtualbox for the same result. 

**Note**: Extracting part1 of the compressed set of files, will usually automatically decompress the rest of the files. 

## Credentials
Username: **swara** 
Password: **mobile**

## Updating SwaraVM
Given that SwaraVM is build on top of Security Onion, we highly encourage using the soup script to automatically install the available updates for both lubuntu and Security Onion. 
* sudo soup

Press enter to confirm and watch for any user input that may be required. 

## Tools and utilities
A majority of the tools included in swaraVM are either cloned from github, installed via pip/pip3 or direct downloads from the respective websites. Most of which have wiki’s or guides for updating the respective tools. This readily simplifies the update process, as you have full control of which tools you would like to update yourself individually. We refer to this approach as **Maintain It Yourself (MIY)**. 

**Note**: Some of the tools and utilities are located in the swara folder on the desktop. They are grouped into the various infosec related fields or disciplines.  
