This will be the easiest part.

We will be installing QEMU which we'll use for hardware virtualization, `libvirt` to manage our virtualization and VMs, OVMF for a powerful virtual UEFI, Virtual Machine Manager to get a nice GUI and some firewall packages required by `libvirt`.
```shell
sudo pacman -Sy qemu libvirt ovmf virt-manager ebtables iptables dnsmasq
```
Enable, start, and we're good to go!
```shell
sudo systemctl enable libvirtd.service virtlogd.socket
sudo systemctl start libvirtd.service virtlogd.socket

sudo virsh net-start default
sudo virsh net-autostart default
```
