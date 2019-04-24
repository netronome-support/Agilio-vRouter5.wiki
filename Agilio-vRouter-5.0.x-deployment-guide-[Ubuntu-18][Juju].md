
# Overview

This guide details the procedure to deploy Contrail 5 on Ubuntu 18 using Juju.

## Requirements 

In this example 4 baremetal machines were used:
* 1x Orchestrator
* 1x Controller (with at least 64 GB RAM)
* 2x Computes

## Wiring Diagram

In the wiring diagram below you'll see that there are 4 machines connected via 2 networks
* mgmt VID u106 
* Underlay VID u2001

![](https://github.com/netronome-support/Agilio-vRouter5/blob/master/cpt%20vrouter5%20UBUNTU%20debugging%20.png)


This document references the following information found in the figure above:

* <orchestrator_LAN_interface> : eno1 on orchestrator node

* <orchestrator_LAN_IP> : IP of eno1 on orchestrator node (eg. 172.26.1.150)

* <orchestrator_LAN_subnet> : subnet (CIDR) of netronome_net (eg. /24)

* <orchestrator_LAN_gateway> : gateway IP of netronome_net (eg. 172.26.1.1)

* <Private_MAAS_management_interface> : Management interface on orchestrator (eg. eno2)

* <profile_name> : profile name of maas instance (eg. admin)

# Step 1 - Prepare Infrastructure

Wire the machines and configure the network devices as indicated in the wiring diagram above

# Step 2 - Setup MAAS

Firstly, deploy ubuntu 18 on the machine (Hereon referred to as the MAAS node).

## Setup MAAS
```
apt-get install ipmitool
apt -y install maas 
snap install juju --classic
# Get the latest Netronome R5 build from our support site.
# Untar the Netronome R5 tarball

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

Define a bridge on the MAAS node.
Add the private management port and bridge configurations.
Typical contents of /etc/netplan/config.yaml are shown below; modify this accordingly.

```
network:
 version: 2
 renderer: networkd
 ethernets:
   <orchestrator_LAN_interface>:
     addresses: [<orchestrator_LAN_IP>/<orchestrator_LAN_subnet>]
     gateway4: <orchestrator_LAN_gateway>
     nameservers:
       search: [netronome.com, za.netronome.com, vrt.netronome.com, pa.netronome.com]
       addresses: [192.168.3.3, 8.8.8.8]

   <Private_MAAS_management_interface>:
     dhcp4: no
     dhcp6: no

 bridges:
   br1:
     interfaces: [<Private_MAAS_management_interface>]
     addresses: [10.1.1.1/24]
     dhcp4: no
     dhcp6: no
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
http://<orchestrator_LAN_IP>:5240/MAAS/#/dashboard
```

Get the ssh key to be used by MAAS and upload to the MAAS webUI under the “admin” tab (top right of MAAS webUI) -> ssh keys
```
cat ~/.ssh/id_rsa.pub
```

The subnet of the bridge created on the MAAS node will reflect in the MAAS webUI under the “subnets” tab.
On the newly created subnet of the bridge (10.1.1.0/24); i.e. the management network:
- Click on “untagged” and enable DHCP (take action drop down).
- Define an appropriate subnet range. An adequate range is [10.1.1.10 , 10.1.1.200].
- Give the subnet a DNS of 8.8.8.8

Next, create an underlay network in MAAS.
- Under the subnets tab on the top panel of the webUI, add a fabric with an appropriate name (eg. fabric-contrail).
- Add a subnet with a corresponding name (eg. contrail_subnet).
- CIDR 10.1.2.0/24
- gateway 10.1.2.1
- DNS 8.8.8.8


## Enlist the rest of the machines to MAAS
### To PXE boot machines
```
for i in 133 134 149;do
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis bootdev pxe
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis power reset
done
```

After PXE booting the physical nodes, new nodes will appear in the MAAS webUI. Edit the names of these nodes to reflect the cluster nodes (confirm using the corresponding populated power configuration in MAAS).


### Configure general MAAS settings
Under MAAS settings:
- Ensure that Ubuntu 18 is used for commissioning and deployment.
- Upload to MAAS the commissioning script (00-maas-01-dagilio) found in /root/Netronome_R5.1.0_build_1_Juju/maas-commissioning-script

Subsequently, commission the physical nodes in MAAS: “take action” drop down and select “commission”.
```
After commissioning the nodes, give the nfp_p0 ports on the control and compute nodes an IP on the underlay network.
```

### Create tags
The following kernel command line options are required by agilio-vrouter, The hugepages for the virtio-forwarder and iommu enablement for the SR-IOV passthrough. This should be done in MAAS by adding a tag with the required kernel options using the following commands:

```
# create tag
maas <profile_name> tags create name='<tag_name>' comment='<a_comment>' kernel_opts='intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=<nr_hugepages>'

## Navigate to the "Agilio" nodes on the MAAS GUI and assign the created tag (Done in MAAS webUI -> Machine configuration)

```

# Step 3 - Configure Juju

## Create three VMs.
These VMs will be used to bootstrap juju, represent a local repository or hold the neutron API container.
```
## Create a maas directory in root on the MAAS node:
sudo mkdir -p ~maas
sudo chown maas:maas ~maas

## Add a login shell for the MAAS user:
sudo chsh -s /bin/bash maas

## Generate an SSH keypair as the MAAS user (Respond with ENTER for each subsequent question until command task completion):
sudo -u maas ssh-keygen

## Add the public key to ~/.ssh/authorized_keys on the VM host so virsh can use SSH without a password. 
sudo -u maas -i ssh-copy-id root@10.1.1.1

## As the maas user, test virsh commands against libvirt at 10.1.1.1:
sudo -u maas virsh -c qemu+ssh://root@10.1.1.1/system list --all
apt-get -y install libvirt-bin libguestfs-tools virtinst net-tools virt-manager

## Create the juju bootstrap VM
vcpus=4
vram=4096
diskS=20
virt-install --name jujubootstrap \
  --disk size=${diskS},path=/var/lib/libvirt/images/jujubootstrap.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br1,model=virtio \
  --boot network \
  --virt-type kvm \
  --import \
  --os-type Linux \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio

## Create the local repository VM
virt-install --name localrepo \
  --disk size=${diskS},path=/var/lib/libvirt/images/localrepo.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br1,model=virtio \
  --boot network \
  --virt-type kvm \
  --import \
  --os-type Linux \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio

## Create the neutron API VM
virt-install --name neutron \
  --disk size=${diskS},path=/var/lib/libvirt/images/neutron.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br1,model=virtio \
  --boot network \
  --virt-type kvm \
  --import \
  --os-type Linux \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio
```
After enlisting each VM, be sure to give each VM the correct name in MAAS.

For each VM, go to the configuration tab and define the following power configuration parameters:
- power type = virsh (virtual systems)
- virsh address = qemu+ssh://root@10.1.1.1/system
- no virsh password (if correct certification used.) or root password.
- virsh VM ID = name given to VM when created (eg. localrepo)
- save

Commission these VMs and give the neutron API VM a tag of "neutron", which will be used in the juju deploy bundle. Furthermore, deploy the local repository VM.

## Bootstrap the Juju controller
```
## Run the following script to enable forwarding, on the MAAS node:
#!/bin/bash

/sbin/iptables -t nat -A POSTROUTING -o <LAN_eth_port> -j MASQUERADE
/sbin/iptables -A FORWARD -i <LAN_eth_port> -o br1 -m state --state RELATED,ESTABLISHED -j ACCEPT
/sbin/iptables -A FORWARD -i br1 -o <LAN_eth_port> -j ACCEPT
sudo sysctl -w net.ipv4.ip_forward=1
```

You can see possible clouds that you can use with `juju clouds` command.
```
$ juju clouds
Cloud        Regions  Default          Type        Description
aws               15  us-east-1        ec2         Amazon Web Services
aws-china          1  cn-north-1       ec2         Amazon China
aws-gov            1  us-gov-west-1    ec2         Amazon (USA Government)
azure             26  centralus        azure       Microsoft Azure
azure-china        2  chinaeast        azure       Microsoft Azure China
cloudsigma         5  hnl              cloudsigma  CloudSigma Cloud
google            13  us-east1         gce         Google Cloud Platform
joyent             6  eu-ams-1         joyent      Joyent Cloud
oracle             5  uscom-central-1  oracle      Oracle Cloud
rackspace          6  dfw              rackspace   Rackspace Cloud
localhost          1  localhost        lxd         LXD Container Hypervisor
```

You can add private or custom clouds for the following provider types:
```
$ juju add-cloud
Cloud Types
  *maas
  manual
  openstack
  oracle
  vsphere
```
```
juju add-cloud mymaas 
## select maas and enter the maas API url; eg. http://<orchestrator_LAN_IP>:5240/MAAS/api/2.0

Pword=`$(cat maas.admin.key)`
juju add-credential mymaas 
## Use credentials: user=admin and password=$Pword

## Then bootstrap the juju VM:
juju bootstrap --debug --no-gui --bootstrap-series=<Ubuntu_series> <maas_cloud> <juju_controller> --to <juju_VM>

For example.
juju bootstrap --debug --no-gui --bootstrap-series=bionic mymaas myjujucontroller --to jujubootstrap.maas
```

# Step 4 - Setup repo:

Copy Netrononome and patched Openstack packages to /var/www/html

```
apt install -y gnupg dpkg-sig rng-tools reprepro apache2
gpg --gen-key
gpg --armor --output vrouter_repo.key --export

## In /root/ build the patched packages.
# Get the latest Netronome R5 vrouter build from our support site.
# Untar the Netronome R5 build

cd /root/Netronome_R5.1.0_build_1_Juju/package_builder/bionic-queens-nova-agilio-builder/
./00_build_dev_env_img.sh
./01_build_packages.sh

## This action returns a tarball and a folder "agilio_debs/" that contains the patched agilio debs.
tar -xf agilio_patched_debs.tar

Or, simply copy the .deb contents of agilio_debs/

## Copy all relevant debs to /var/www/html/
cd /var/www/html/

## Option 1:
cp /root/Netronome_R5.1.0_build_1_Juju/package_builder/bionic-queens-nova-agilio-builder/agilio_patched_debs/*.deb .

## Option 2:
cp /root/Netronome_R5.1.0_build_1_Juju/package_builder/bionic-queens-nova-agilio-builder/agilio_debs/*.deb .

## Next, copy the dependencies to the repo.
cp /root/Netronome_R5.1.0_build_1_Juju/dependencies/*.deb .

## Make repository configuration directory.
cd /var/www/html/
mkdir -p ubuntu/conf
cd ubuntu/conf
 
cat <<EOF > distributions
Origin: contrail.juniper.net
Label: contrail.juniper.net
Codename: bionic
Architectures: amd64 source
Components: main
Description: Contrail 5 Repository
SignWith: yes
DebOverride: override.bionic
DscOverride: override.bionic
EOF
 
cat <<EOF > options
verbose
ask-passphrase
basedir /var/www/html/ubuntu
EOF
 
touch override.bionic
 
cd /var/www/html/ubuntu
reprepro --ask-passphrase -Vb . includedeb bionic /var/www/html/*.deb

## The local repository key must be added to MAAS.
cd /root/
cat vrouter_repo.key

## Add this key and repo VM URL to MAAS (MAAS GUI -> Settings -> Package repositories)
## Select "Add repository"
Name = Contrail
URL = http://<localrepo_IP>/ubuntu
Key = <The output of “cat vrouter_repo.key”>
Distribution = bionic
Component = main
```

# Step 5 - Deploy

## Download charms:
```
## On the MAAS node.
cp -R /root/Netronome_R5.1.0_build_1_Juju/charm-agilio-vrouter5 /root/
mkdir charms; cd charms
git clone https://github.com/Juniper/contrail-charms -b R5
cd contrail-charms/

```

## Grab example bundle here

[Example bundle - Agilio/Kernel/DPDK](https://github.com/netronome-support/Agilio-vRouter5/blob/master/agilio-vrt5-docker-bundle-5.1.0.yaml)

In the example bundle script, modify the following sections:
- Add your contrail registry credentials to _&docker-user_ and _&docker-password_ in the bundle.
- Machine tags.
- vhost-gateway: "10.1.2.1"
- physical-interface: "nfp_p0"
- control-network: "10.1.2.0/24"

## Deploy
```
juju deploy agilio-vrt5-docker-bundle-5.1.0 --debug
```

NOTE: Contrail requires NTPq, and vanilla Bionic uses Chrony, hence during deployment run the following:
```
juju run --application ntp "apt-get -y install ntp"
```

Follow deployment status
```
juju status
```

To accelerate the compute nodes (NB. This step is only required to accelerate a Vanilla compute)
```
juju add-relation agilio-vrouter5:juju-info nova-compute:juju-info
```

## Operational details
### Default horizon creds
* Domain: admin_domain
* Admin: admin
* Password: password (configured in the bundle)

#############################################################


Configuration
-------------

- ## Contrail-agent
    [Contrail-agent specs](contrail-agent/README.md)

- ## Contrail-analytics
    [Contrail-analytics specs](contrail-analytics/README.md)

- ## Contrail-analyticsdb
    [Contrail-analyticsdb specs](contrail-analyticsdb/README.md)

- ## Contrail-controller
    [Contrail-controller specs](contrail-controller/README.md)

- ## Contrail-keystone-auth
    [Contrail-keystone specs](contrail-keystone/README.md)

- ## Contrail-openstack
    [Contrail-openstack specs](contrail-openstack/README.md)
