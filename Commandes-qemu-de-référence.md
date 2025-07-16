Création d'un disque:

qemu-img create -f qcow2 ubuntu-disk.qcow2 20G

Boot le CD-ROM:

qemu-system-x86_64 -m 2048 -boot d -cdrom ubuntu-XX.XX-desktop-amd64.iso -hda ubuntu-disk.qcow2
