
# Overview

This guide details the procedure to deploy Contrail 5 on Ubuntu 18 using Juju.

## Requirements 

In this example 4 baremetal machines were used:
* 1x Orchestrator
* 1x Controller
* 2x Computes

## Wiring Diagram

In the wiring diagram below you'll see that there are 4 machines connected via 2 networks
* mgmt VID u106 
* Underlay VID u2001

![](https://github.com/netronome-support/Agilio-vRouter5/blob/master/cpt%20vrouter5%20UBUNTU%20debugging%20.png)


# Step 1 - Prepare Infrastructure

Wire the machines and configure the network devices as indicated in the wiring diagram above

# Step 2 - Setup MAAS

Firstly, deploy ubuntu 18 on the machine

## Setup MAAS
```
apt-get install ipmitool
apt -y install maas 
snap install juju --classic

dpkg-reconfigure maas-region-controller
maas createadmin
```

## Enlist the rest of the machines to MAAS
```
# to PXE boot machines

for i in 133 134 149;do
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis bootdev pxe
ipmitool -I lanplus -H 172.26.2.$i -U ADMIN -P ADMIN chassis power reset
done
```

## Create tags
- The following kernel command line options are required by agilio-vrouter, The hugepages for the virtio-forwarder and iommu enablement for the SR-IOV passthrough. This should be done in MAAS by adding a tag with the required kernel options using the following commands:

```
# log into MAAS
maas-region apikey --username=admin > maas.admin.key
maas login admin http://localhost:5240/MAAS/api/2.0 - < maas.admin.key

# create tag
maas <profile_name> tags create name='<tag_name>' comment='<a_comment>' kernel_opts='intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=<nr_hugepages>'
```

- Navigate to the "Agilio" nodes on the MAAS GUI and assign the created tag


# Step 3 - Configure Juju

## Create Juju controller VM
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

## Bootstrap the Juju controller
```
juju bootstrap --bootstrap-series=bionic mymaas jujuvm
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

As an example for maas:
```
juju add-cloud mymaas       #select cloud type: maas, enter the API endpoint url e.g. http://172.26.1.143:5240/MAAS/)

maas-region apikey --username=admin > maas.admin.key
juju add-credential mymaas  #add credentials(admin and maas.admin.key)
```

# Step 4 - Setup repo:

Copy Netrononome and patched Openstack packages to /var/www/html

```
# apt install -y gnupg dpkg-sig rng-tools reprepro apache2
# gpg --gen-key
# gpg --armor --output vrouter_repo.key --export

# cd /var/www/html/
# mkdir -p ubuntu/conf
# cd ubuntu/conf
 
# cat <<EOF > distributions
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
 
# cat <<EOF > options
verbose
ask-passphrase
basedir /var/www/html/ubuntu
EOF
 
# touch override.bionic
 
# cd /var/www/html/ubuntu
# reprepro --ask-passphrase -Vb . includedeb bionic /var/www/html/*.deb
```

**Add the repository to MAAS (MAAS GUI -> Settings -> Package repositories)


# Step 5 - Deploy

## Download charms:
```
git clone https://github.com/Juniper/contrail-charms -b R5
```

## Grab example bundle here

[Example bundle - Agilio/Kernel/DPDK](https://github.com/netronome-support/Agilio-vRouter5/blob/master/agilio-vrt5-docker-bundle-5.1.0.yaml)

Add your contrail registry credentials to _&docker-user_ and _&docker-password_ in the bundle

## Deploy
```
juju deploy agilio-vrt5-docker-bundle-5.1.0
```

NOTE: Contrail requires NTPq, and vanilla Bionic uses Chrony, hence during deployment run the following:
```
juju run --application ntp "apt-get -y install ntp"
```

Follow deployment status
```
juju status
```

## Operational details
### Default horizon creds
* Domain: admin_domain
* Admin: Admin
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
