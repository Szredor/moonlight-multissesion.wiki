# VM folder

Server software should has access to a folder of given structure.
This folder contains templates for new VMs, disks images (and potentially more).

## Subfolders
1. disks - contains disk images for work VMs and blank folder, which contains blank disk image for work VMs(server creates differential file to this image and saves it to disks folder).


