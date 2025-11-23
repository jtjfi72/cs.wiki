Näytön resoluutio säätöä<br/>
<br/>
sudo nano /etc/default/grub GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:4096x2160"<br/>
<br/>
sudo update-grub<br/>
<br/>
sudo apt install linux-image-extra-virtual<br/>
<br/>
Shutdown the VM and open PowerShell as administrator on host machine and run below. Replace "ubuntu" with your vm name.<br/>
set-vmvideo -vmname ubuntu -horizontalresolution:4096 -verticalresolution:2160 -resolutiontype single<br/>