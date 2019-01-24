# Agilio vRouter5 deployment guide on Ubuntu 18 using Juju

# Overview

This guide details the procedure to deploy Contrail 5 on Ubuntu 18 using Juju.

# Requirements 

In this example 4 baremetal machines were used:
1x Orchestrator
1x Controller
2x Computes

# Wiring Diagram

In the wiring diagram below you'll see that there are 4 machines connected via 2 networks(Overlay VID u106 and underlay VID u2001)

![](https://github.com/netronome-support/Agilio-vRouter5/blob/master/cpt%20vrouter5%20UBUNTU%20debugging%20.png)


# Step 1 - Wire the machines and configure the network devices as indicated above^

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

# Step 3 - Configure Juju

## Create Juju controller VM
[Create and PXE boot Juju VM](https://github.com/netronome-support/Agilio-vRouter5/wiki/Create-Juju-VM)

## Enable internet access to VMs
```
iptables -A FORWARD -i eno1 -o br0 -m state --state RELATED,ESTABLISHED -j ACCEPT 
iptables -A FORWARD -i br0 -o eno1 -j ACCEPT
iptables -t nat -A POSTROUTING -o eno1 -j MASQUERADE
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

# Step 4 - Deploy

## Download charms:
```
git clone https://github.com/Juniper/contrail-charms -b R5
```

## Grab example bundle here
[Example bundle](https://github.com/netronome-support/Agilio-vRouter5/blob/master/mario-contrail5-docker-bundle.yaml)

Add your credentials to &docker-user and &docker-password^

Run
```
juju deploy mario-contrail5-docker-bundle.yaml
```

Follow deployment status
```
juju status
```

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
