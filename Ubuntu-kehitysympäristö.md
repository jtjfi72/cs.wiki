Hyper-v ubuntu kehitysympäristö

Näytön resoluutio säätöä

sudo nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:4096x2160"

sudo update-grub

sudo apt install linux-image-extra-virtual

Shutdown the VM and open PowerShell as administrator on host machine and run below. Replace "ubuntu" with your vm name. 
set-vmvideo -vmname ubuntu -horizontalresolution:4096  -verticalresolution:2160 -resolutiontype single