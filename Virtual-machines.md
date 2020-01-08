# Virtual machines

There are two types of VM here:
* gaming VM,
* work VM.

## Work VM
Every user has his/her personal work VM. On user's login server starts his/her personal VM.
Server creates this VM when user logs in for the first time.
Server creates a difference disk file form template defined earlier(in [VM directory](https://github.com/Szredor/moonlight-multissesion/wiki/VM-directory)) and adds VM to libvirt database.
Lack of this VM isn't critical, server should first try to create it quickly and on failure will run normally.

Work VMs have to be named with prefix (stated in config file - default "win-work") and end with "-<username>".

## Gaming VM
This VM is share between users and must meet those requirements:
* runs Windows (10 is preffered),
* has installed Nvidia GeForce Experience with ability to stream gameplay,
* has installed slave software (and added to startup),
* has static IP address.
Then this VM can also:
* has installed some guest agent software (for qemu it's qemu-guest-agent).

Gaming VMs have to be named with prefix (stated in config file - default "g") and end with number (0,1,2,...).
Gaming virtual machines are the most power consumptious and costful resources, so server boots them as much as the users are logged in.
When user ask server to play on gaming VM, it finds first empty gaming VM and gives it's IP address to client.

To setup Nvidia GFE properly it has to find some real Nvidia graphic card. So your computer has to virtualization technology enabled and set PCI Passthrough card to VM.
Deatails are described here: [PCI passthrough via OVMF](https://wiki.archlinux.org/index.php/PCI_passthrough_via_OVMF).
To play smoothly on VM with passed GPU look at CPU Pinning and Memory Hugepages on this site.

