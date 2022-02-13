Ensure that your motherboard has enabled support for KVM in the BIOS.
For Asus motherboards:
![image](https://user-images.githubusercontent.com/46638807/153773282-b4111963-648d-44e2-8702-0ce331948a59.png)


## Im unsure if the following steps are necessary so please test if it is working now. ##
Download the KVM modules:
sudo pacman -S qemu virt-manager virt-viewer dnsmasq vde2 bridge-utils openbsd-netcat

Start virtualization libs:
sudo systemctl enable libvirtd.service
sudo systemctl start libvirtd.service

Make libvirt group:
sudo usermod -a -G libvirt $(whoami)
newgrp libvirt
sudo systemctl restart libvirtd.service


