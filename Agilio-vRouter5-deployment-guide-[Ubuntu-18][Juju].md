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

# Step 2 - Configure orchestrator

## Deploy ubuntu 18 on the machine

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




1. Install cloud and juju on the dedicated machine from where the deploy is started:
```
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install juju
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

[Using MAAS with Juju](https://docs.jujucharms.com/2.4/en/clouds-maas)

3. Create controller:
```
juju bootstrap --bootstrap-series=xenial <cloud name> <controller name>
```
[Bootstrapping controller](https://docs.jujucharms.com/2.4/en/controllers-creating)

4. Download charms:
```
git clone https://github.com/Juniper/contrail-charms -b R5
```

5. Deploy Contrail:

  You can deploy charms in bundle or manually.

  [Charm bundles](https://docs.jujucharms.com/2.4/en/charms-bundles)

- With bundle:
    - Create or modify the Juju deployment bundle yaml file to point to machines in which the contrail-charms should be deployed and to include options you need.
    - Deploy the bundle using the command `juju deploy <bundle_yaml_file>`
    - [Example of bundle.yaml file for deployment of OpenStack and Contrail in Amazon environment.](./contrail-docker-bundle-ha.yaml)

- Manually

    [How to deploy Contail with OpenStack](./manual-deploy.md)

    [Using the Manual cloud with Juju](https://docs.jujucharms.com/2.4/en/clouds-manual)

6. You can check the status of your deployment using `juju status` command.
[Unit status. Juju documentation.](https://docs.jujucharms.com/2.4/en/reference-status)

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
