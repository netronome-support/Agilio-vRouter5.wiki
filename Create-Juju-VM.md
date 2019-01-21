## create bridge on the host
```
network:
 version: 2
 ethernets:
   eno1:
     addresses: [172.26.1.150/22]
     gateway4: 172.26.0.1
     nameservers:
       search: [netronome.com, za.netronome.com, vrt.netronome.com, pa.netronome.com]
       addresses: [192.168.3.3, 8.8.8.8]
   eno2:
     dhcp4: no
 bridges:
   br0:
    interfaces: [eno2]
    addresses: [10.0.20.1/24]
```

## Enable internet access to mgmt network
```
iptables -A FORWARD -i eno1 -o br0 -m state --state RELATED,ESTABLISHED -j ACCEPT 
iptables -A FORWARD -i br0 -o eno1 -j ACCEPT
iptables -t nat -A POSTROUTING -o eno1 -j MASQUERADE
```

## Create VM to PXE boot
```
vcpus=4
vram=4096
virt-install --name jujuvm \
  --disk size=20,path=/var/lib/libvirt/images/jujuvm.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br0,model=virtio \
  --boot network \
  --virt-type kvm \
  --import \
  --os-variant ubuntu18.04 \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio
```

## Configure machine IPMI in MAAS

      qemu+ssh://root@127.0.0.1/system

