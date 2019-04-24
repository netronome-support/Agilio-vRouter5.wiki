# Overview

This guide details the procedure to deploy Contrail 5.1.0 on Bionic using Juju and containers.

## Requirements 
### Software
* Netronome's agilio-vrt5-juju bundle 
* Juniper hub credentials for registry access

### Hardware
In this example 4 baremetal machines were used:
* 1x Orchestrator/JH(Jump Host)
* 1x Controller (with at least 64 GB RAM)
* 2x Computes

In the wiring diagram below you'll see that there are 4 machines connected via 2 networks
* MGMT - VID u106 
* UNDERLAY - VID u2001

Note: A 3rd network is used for external access to the JH

![](https://github.com/netronome-support/Agilio-vRouter5/blob/master/agilio-vrouter-5.1.0_example_wiring.png)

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

Define 2x bridges on the JH 
1. br0 provides outside access to the rest of the computes in the cluster
2. br1 provides underlay connectivity to the VMs on the JH such as neutron-api

Typical contents of /etc/netplan/config.yaml are shown below; modify this accordingly.

```
network:
 version: 2
 renderer: networkd
 ethernets:
   <EXTERNAL_interface>:
     addresses: [<EXTERNAL_IP>/<subnet>]
     gateway4: <EXTERNAL_gateway>
     nameservers:
       search: [netronome.com, za.netronome.com, vrt.netronome.com, pa.netronome.com]
       addresses: [192.168.3.3, 8.8.8.8]
   <MGMT_interface>:
     dhcp4: no
   <UNDERLAY_interface>:
     dhcp4: no
 bridges:
   br0:
     interfaces: [MGMT_interface>]
     addresses: [10.0.20.1/24]
   br1:
     interfaces: [UNDERLAY_interface>]
     addresses: [10.0.50.1/24]
```

To generate and apply the required configuration for the renderers use: 
```
sudo netplan generate
sudo netplan apply
```

Run the following script to enable forwarding over br0:
```
#!/bin/bash

/sbin/iptables -t nat -A POSTROUTING -o <MGMT_interface> -j MASQUERADE
/sbin/iptables -A FORWARD -i <MGMT_interface> -o br0 -m state --state RELATED,ESTABLISHED -j ACCEPT
/sbin/iptables -A FORWARD -i br0 -o <MGMT_interface> -j ACCEPT
sudo sysctl -w net.ipv4.ip_forward=1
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

### Configure general MAAS settings
Under MAAS settings:
- Ensure that Ubuntu 18 is used for commissioning and deployment.

Subsequently, commission the physical nodes in MAAS: “take action” drop down and select “commission”.
```
After commissioning the nodes, give the MGMT & UNDERLAY ports on the control and compute nodes IP addresses on the mgmt and underlay network respectively.
```


### Create tags
The following kernel command line options are required by agilio-vrouter:
* Sufficient 2M hugepages for the virtio-forwarder 
* iommu enablement for the SR-IOV passthrough

This should be done in MAAS by adding a tag with the required kernel options using the following commands:

```
# Log into MAAS
maas-region apikey --username=admin > maas.admin.key
maas login <profile_name> http://localhost:5240/MAAS/api/2.0 - < maas.admin.key

# Create tag
maas <profile_name> tags create name='<tag_name>' comment='<a_comment>' kernel_opts='intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=<nr_hugepages>'
```
Note: Virtio-forwarder requires at least 1375x 2M hugepages

The next step is to assign the above created tags to the accelerated-computes. Navigate to the "Agilio" nodes on the MAAS GUI and assign the created tag (Done in MAAS webUI -> Machine configuration)

# Step 3 - Create Virtual Machines for the Juju controller and Neutron-API

## Create the juju bootstrap VM
```
vcpus=4
vram=4096
dsize=20

virt-install --name jujubootstrap \
  --disk size=${dsize},path=/var/lib/libvirt/images/jujubootstrap.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br0,model=virtio \
  --boot network \
  --virt-type kvm \
  --import \
  --os-type Linux \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio
```
## Create the neutron API VM
```
virt-install --name neutron \
  --disk size=${dsize},path=/var/lib/libvirt/images/neutron.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network bridge=br0,model=virtio \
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
- virsh address = qemu+ssh://root@10.0.20.1/system
- no virsh password (if correct certification used.) or root password.
- virsh VM ID = name given to VM when created (eg. localrepo)
- save

Commission these VMs and tag them accordingly in the MAAS gui: give the neutron API VM a tag of "neutron" and the Juju controller VM a tag of "juju".

# Step 4 - Configure Juju

Execute the following on the JH server:
1. Generate MAAS key:
```
maas-region apikey --username=admin > maas.admin.key
maas login admin http://localhost:5240/MAAS/api/2.0 - < maas.admin.key
```
2. Add a maas cloud for juju:
- juju add-cloud mymaas (select maas and enter the maas API url e.g. http://172.26.1.143:5240/MAAS/)
- juju add-credential mymaas (admin and maas.admin.key generated in step 1)

3. Bootstrap the juju controller:
- juju bootstrap --debug --no-gui --bootstrap-constraints tags=juju mymaas myjujucontroller


# Step 5 - Setup repo with patched openstack-nova packages:

## Use package builder build nova packages
NOTE: the package builder is shipped in the agilio-vrt5-juju bundle 
```
cd agilio-vrt5-juju-bundle/bionic-queens-nova-agilio-builder/
./00_build_dev_env_img.sh
./01_build_packages.sh

## This action returns a tarball and a folder "agilio_debs/" that contains the patched agilio debs. Copy the aforementioned debs to /var/www/html/
```

## Setup repo to host packages
```
apt install -y gnupg dpkg-sig rng-tools reprepro apache2
gpg --gen-key
gpg --armor --output vrouter_repo.key --export #remember the location of this key for future steps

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
```

## Add the repo to MAAS

Navigate to MAAS GUI -> Settings -> Package repositories
1. Select "Add repository" and complete the form:
Name = vrouter_repo
URL = http://<MGMT_IP>/ubuntu
Key = <The output of “cat vrouter_repo.key”>
Distribution = bionic
Component = main
```

# Step 6 - Deploy

Extract the supplied agilio-vrouter-juju archive and navigate to the agilio-vrt5-juju-bundle directory

1. Clone the contrail charms repo
```
./pull-contrail-charms.sh
```

2. Modify the juju bundle **agilio-vrt-5.1.0-0.0_bundle.yaml** as required  

3. Deploy 
```
./deploy
```

# Step 7 - Nightly build debugging
5.1.x is currently only available as a nightly build, hence chances are good issues will be run into.

One such well known issue in build 573 is hostname related, where the following workaround is applicable:
On the controller:
1. Append the hosts file with the mgmt and underlay IP addresses along with the machine's hostname
```
underlay_ip=10.0.50.20
mgmt_ip=10.0.20.20
 echo $underlay_ip `hostname` >> /etc/hosts
 echo $mgmt_ip `hostname` >> /etc/hosts
```
2. Restart all of the containers
```
cd /etc/contrail
for dir in `echo config_api redis analytics_database analytics config_database control webui`
do 
cd $dir
docker-compose down
docker-compose up -d
cd ..
done
```
