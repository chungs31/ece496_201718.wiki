### Loading compiled bitstream

1. cd /mnt/system - If this folder is empty, it needs to be mounted. 
2. sudo mount /dev/mmcblk0p1/ /mnt/system
3. Store bitstream as "xillydemo.bit"
4. sudo reboot

**absolutely do not modify boot.bin, devicetree.dtb, uImage**