# Overview

This guide details the procedure to deploy Contrail 5.1.0 on Bionic using Juju and containers.

## Requirements 

In this example 4 baremetal machines were used:
* 1x Orchestrator/JH(Jump Host)
* 1x Controller (with at least 64 GB RAM)
* 2x Computes

In the wiring diagram below you'll see that there are 4 machines connected via 2 networks
* mgmt VID u106 
* Underlay VID u2001

Note: A 3rd network is used for outside access to the JH

![](https://github.com/netronome-support/Agilio-vRouter5/blob/master/cpt%20vrouter5%20UBUNTU%20debugging%20.png)

# Step 1 - Prepare Infrastructure

Wire the machines and configure the network devices as indicated in the wiring diagram above

# Step 2 - Setup MAAS

Firstly, deploy ubuntu 18 on the JH

## Setup MAAS
```
apt-get install ipmitool
apt -y install maas 
snap install juju --classic

dpkg-reconfigure maas-region-controller
ssh-keygen
maas createadmin
## e.g. admin/netronome
```
Log into MAAS.
```
maas-region apikey --username=admin > maas.admin.key
maas login admin http://localhost:5240/MAAS/api/2.0 - < maas.admin.key
```

Define a bridge on the JH for outside access to the rest of the computes in the cluster.

Typical contents of /etc/netplan/config.yaml are shown below; modify this accordingly.

```
network:
 version: 2
 renderer: networkd
 ethernets:
   <OUTSIDE_interface>:
     addresses: [<OUTSIDE_IP>/<subnet>]
     gateway4: <OUTSIDE_gateway>
     nameservers:
       search: [netronome.com, za.netronome.com, vrt.netronome.com, pa.netronome.com]
       addresses: [192.168.3.3, 8.8.8.8]

   <Private_LAN_interface>:
     dhcp4: no

 bridges:
   br1:
     interfaces: [<Private_LAN_interface>]
     addresses: [10.0.20.1/24]
     dhcp4: no
     parameters:
       stp: false
       forward-delay: 0
```

To generate and apply the required configuration for the renderers use: 
```
sudo netplan generate
sudo netplan apply
```

Log into the MAAS webUI using (credentials: admin/netronome):
```
http://<MAAS_node_IP>:5240/MAAS/#/dashboard
```

The subnet of the bridge created on the MAAS node will reflect in the MAAS webUI under the “subnets” tab.
On the newly created subnet of the bridge (10.0.20.0/24); i.e. the management network:
- Click on “untagged” and enable DHCP (take action drop down).
- Define an appropriate subnet range e.g. [10.0.20.10 , 10.0.20.200].
- Give the subnet a DNS of 8.8.8.8

Next, create an underlay network in MAAS.
- Under the subnets tab on the top panel of the webUI, add a fabric with an appropriate name (eg. fabric-contrail).
- Add a subnet with a corresponding name (eg. contrail_subnet).
- CIDR 10.0.50.0/24
- gateway 10.0.50.1
- DNS 8.8.8.8

## Enlist the rest of the machines to MAAS by booting them from the network/PXE
### To PXE boot machines via IPMI
```
for i in 133 134 149;do
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis bootdev pxe
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis power reset
done
```

After PXE booting the physical nodes, new nodes will appear in the MAAS webUI. Edit the names of these nodes to reflect the cluster nodes (confirm using the corresponding populated power/IPMI configuration in MAAS).

