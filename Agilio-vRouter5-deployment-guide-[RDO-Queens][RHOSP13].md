### Example configuration files can be found [here](https://github.com/netronome-support/Agilio-vRouter5/tree/master/vrouter5_rdo_example_files)

# Setup build environment and patch sources
Note: Releases from 5.0(master from 25th of Jan) and later do not require containers to be patched**

* https://github.com/Juniper/contrail-dev-env/blob/R5.0/README.md
* https://github.com/netronome-support/Agilio-vRouter5/wiki/Build-patched-containers

# Introduction
Currently the following combinations of Operating System/OpenStack/Deployer/Contrail are supported:

| Operating System  | OpenStack         | Deployer              | Contrail               |
| ----------------- | ----------------- | --------------------- | ---------------------- |
| RHEL 7.5          | OSP13             | OSPd13                | Contrail 5.0.1         |
| CentOS 7.5        | RDO queens/stable | tripleo queens/stable | Tungsten Fabric latest |

# Configuration elements
1. Infrastructure
2. Undercloud
3. Overcloud



# Infrastructure considerations
There are many different ways on how to create the infrastructure providing
the control plane elements. In this example all control plane functions
are provided as Virtual Machines hosted on KVM hosts

- KVM host(Can have multiple instances):
  OpenStack Controller 1
  Contrail Controller 1

## sample toplogy
### Layer 1
```
   +-------------------------------+
   |KVM host 3                     |
 +-------------------------------+ |
 |KVM host 2                     | |
+------------------------------+ | |
|KVM host 1                    | | |
|  +-------------------------+ | | |
|  |  Contrail Controller 1  | | | |
| ++-----------------------+ | | | |      +----------------+
| | OpenStack Controller 1 | | | | |      |Compute Node N  |
| |                        | | | | |    +----------------+ |
| | +-----+        +-----+ +-+ | | |    |Compute Node 2  | |
| | |VNIC1|        |VNIC2| |   | | |  +----------------+ | |
| +----+--------------+----+   | | |  |Compute Node 1  | | |
|      |              |        | | |  |                | | |
|    +-+-+          +-+-+      | | |  |                | | |
|    |br0|          |br1|      | | |  |                | | |
|    +-+-+          +-+-+      | +-+  |                | | |
|      |              |        | |    |                | | |
|   +--+-+          +-+--+     +-+    | +----+  +----+ | +-+
|   |NIC1|          |NIC2|     |      | |NIC1|  |NIC2| +-+
+------+--------------+--------+      +---+-------+----+
       |              |                   |       |
+------+--------------+-------------------+-------+--------+
|                                                          |
|                          Switch                          |
+----------------------------------------------------------+
```

### Layer 2
```
+--------------------------------------------+
|                             KVM            |
|  +--------------+  +---------------------+ |
|  | OpenStack    |  | Contrail Controller | |
|  | Controller   |  |                     | |
|  |              |  |                     | |
|  | +----------+ |  | +-------+  +------+ | |
|  | |  VNIC1   | |  | | VNIC1 |  | VNIC2| | |
|  +--------------+  +---------------------+ |
|     | | | | | |       | | | |        |     |
|  +------------------------------+ +------+ |
|  |  | | | | | |       | | | |   | |  |   | |
|  | +--------------------------+ | |  |   | |
|  | |  | | | | |         | | |   | |  |   | |
|  | | +------------------------+ | |  |   | |
|  | | |  | | | |           | |   | |  |   | |
|  | | | +----------------------+ | |  |   | |
|  | | | |  | | |             |   | |  |   | |
|  | | | | +--------------------+ | |  |   | |
|  | | | | |  | |                 | |  |   | |
|  | | | | | +------------------+ | |  |   | |
|  | | | | | |  |                 | |  |   | |
|  | | | | | | +----------------+ | |  |   | |
|  | | | | | | |                  | |  |   | | +--------------------+
|  | | | | | | |   br0            | |  |br1| | | Compute Node       |
|  +------------------------------+ +------+ | |                    |
|    | | | | | |                       |     | |                    |
| +-------------+                   +------+ | | +-------+ +------+ |
| |   NIC1      |                   | NIC2 | | | | NIC1  | | NIC2 | |
+--------------------------------------------+ +--------------------+
     | | | | | |                       |          | | | |     |
 +---------------------------------------------------------------+
 | |    ge0      |                 | ge1  |     |  ge2  |  | ge3 |
 | +-------------+  switch         +------+     +-------+  +-----+
 |   | | | | | |                      |          | | |       |   |
 |   | | | | | |                      |          | | |       |   |
 |   | | | | | |  tenant (no vlan) -> +----------------------+   |
 |   | | | | | |                                 | | |           |
 |   | | | | | +---storage_mgmt (vlan750)        | | |           |
 |   | | | | |                                   | | |           |
 |   | | | | +-----storage (vlan740)             | | |           |
 |   | | | |                                     | | |           |
 |   | | | +-------management (vlan730)--------------+           |
 |   | | |                                       | |             |
 |   | | +---------external_api (vlan720)        | |             |
 |   | |                                         | |             |
 |   | +-----------internal_api (vlan710)----------+             |
 |   |                                           |               |
 |   +-------------provisioning (vlan700)--------+               |
 |                                                               |
 +---------------------------------------------------------------+
```

# Infrastructure configuration

## Physical switch
- ge0
-- all networks (vlan700,10,20,30,40,50) are configured as trunks
- ge1
-- tenant network is untagged and can be a trunk
- ge2
-- provisioning network (vlan700) is the native vlan
-- all other networks (vlan710,20,30,40,50) are configured as trunks
- ge3
-- tenant network is untagged and can be trunk

## Control plane KVM host preparation (KVM 1-3)
### on all KVM hosts

The control plane KVM hosts will host the control plane VMs. Each KVM host
will need virtual switches and the virtual machine definitions. The tasks
described must be done on each of the three hosts.
NIC 1 - 3 have to be substituded with real NIC names.


### Install basic packages
```
yum install -y libguestfs \
 libguestfs-tools \
 openvswitch \
 virt-install \
 kvm libvirt \
 libvirt-python \
 python-virtualbmc \
 python-virtinst
```

### Start libvirtd & ovs
```
systemctl start libvirtd
systemctl start openvswitch
```

#### vSwitch configuration:
- br0
-- provisioning network (vlan700) is the native vlan
-- all other networks (vlan710,20,30,40,50) are configured as trunks
- br1
-- tenant network is untagged

#### Create virtual switches for the undercloud VM
```
NIC1=eno2
NIC2=ens1f0
ovs-vsctl add-br br0
ovs-vsctl add-br br1
ovs-vsctl add-port br0 NIC1
ovs-vsctl add-port br1 NIC2
cat << EOF > br0.xml
<network>
  <name>br0</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
  <virtualport type='openvswitch'/>
  <portgroup name='overcloud'>
    <vlan trunk='yes'>
      <tag id='700' nativeMode='untagged'/>
      <tag id='710'/>
      <tag id='720'/>
      <tag id='730'/>
      <tag id='740'/>
      <tag id='750'/>
    </vlan>
  </portgroup>
</network>
EOF
cat << EOF > br1.xml
<network>
  <name>br1</name>
  <forward mode='bridge'/>
  <bridge name='br1'/>
  <virtualport type='openvswitch'/>
</network>
EOF
virsh net-define br0.xml
virsh net-start br0
virsh net-autostart br0
virsh net-define br1.xml
virsh net-start br1
virsh net-autostart br1
```

### setup vm templates, vbmc and create ironic list (on all hosts hosting overcloud nodes)
```
#setup vbmc
yum install -y gcc python-devel libvirt-devel python-pip
pip install virtualbmc

num=0
ipmi_user=ADMIN
ipmi_password=ADMIN
libvirt_path=/var/lib/libvirt/images
port_group=overcloud
prov_switch=br0

# Define VM roles and their count
ROLES=contrail-controller:1,control:1

/bin/rm ironic_list
IFS=',' read -ra role_list <<< "${ROLES}"
for role in ${role_list[@]}; do
  role_name=`echo $role|cut -d ":" -f 1`
  role_count=`echo $role|cut -d ":" -f 2`
  for count in `seq 1 ${role_count}`; do
    echo $role_name $count
    qemu-img create -f qcow2 ${libvirt_path}/${role_name}_${count}.qcow2 99G
    virsh define /dev/stdin <<EOF
    $(virt-install --name ${role_name}_${count} \
--disk ${libvirt_path}/${role_name}_${count}.qcow2 \
--vcpus=4 \
--ram=16348 \
--network network=br0,model=virtio,portgroup=${port_group} \
--network network=br1,model=virtio \
--virt-type kvm \
--cpu host \
--import \
--os-variant rhel7 \
--serial pty \
--console pty,target_type=virtio \
--graphics vnc \
--print-xml)
EOF
    vbmc add ${role_name}_${count} --port 1623${num} --username ${ipmi_user} --password ${ipmi_password}
    vbmc start ${role_name}_${count}
    prov_mac=`virsh domiflist ${role_name}_${count}|grep ${prov_switch}|awk '{print $5}'`
    vm_name=${role_name}-${count}-`hostname -s`
    kvm_ip=`ip route get 1  |grep src |awk '{print $7}'`
    echo ${prov_mac} ${vm_name} ${kvm_ip} ${role_name} 1623${num}>> ironic_list
    num=$(expr $num + 1)
  done
done
```
There will be one ironic_list file per KVM host. The ironic_list files of all KVM hosts
has to be combined on the overcloud.
This is an example of a full list across three KVM hosts:
```
#MAC                      #NAME                      #IP           #PROFILE  #PORT
52:54:00:c3:ad:72 control-1-compute4 172.26.1.146 control 16231
0c:c4:7a:83:00:0c compute-1 172.26.2.141 compute 623
0c:c4:7a:82:fd:a4 compute-2 172.26.2.142 compute 623
```

This list will be needed on the undercloud VM later on.
With that the control plane VM KVM host preparation is done.

## create undercloud VM on KVM host hosting the undercloud
### CentOS 7.5
```
mkdir images
curl https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud-1802.qcow2.xz -o images/CentOS-7-x86_64-GenericCloud-1802.qcow2.xz
zx -d images/CentOS-7-x86_64-GenericCloud-1802.qcow2.xz
cloud_image=images/CentOS-7-x86_64-GenericCloud-1804_02.qcow2
```
### RHEL 7.5

```
mkdir ~/images
```
Download rhel-server-7.5-update-1-x86_64-kvm.qcow2 from RedHat portal to ~/images
```
cloud_image=~/images/rhel-server-7.5-update-1-x86_64-kvm.qcow2
```

## customize the undercloud vm image
```
undercloud_name=queensa
undercloud_suffix=local
root_password=contrail123
stack_password=contrail123
export LIBGUESTFS_BACKEND=direct
qemu-img create -f qcow2 /var/lib/libvirt/images/${undercloud_name}.qcow2 100G
virt-resize --expand /dev/sda1 ${cloud_image} /var/lib/libvirt/images/${undercloud_name}.qcow2
virt-customize  -a /var/lib/libvirt/images/${undercloud_name}.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:${root_password} \
  --hostname ${undercloud_name}.${undercloud_suffix} \
  --run-command 'useradd stack' \
  --password stack:password:${stack_password} \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
```

## virsh define undercloud VM
```
vcpus=8
vram=32000
virt-install --name ${undercloud_name} \
  --disk /var/lib/libvirt/images/${undercloud_name}.qcow2 \
  --vcpus=${vcpus} \
  --ram=${vram} \
  --network network=default,model=virtio \
  --network network=br0,model=virtio,portgroup=overcloud \
  --virt-type kvm \
  --import \
  --os-variant rhel7 \
  --graphics vnc \
  --serial pty \
  --noautoconsole \
  --console pty,target_type=virtio
```

## start the undercloud
```
virsh start ${undercloud_name}
```

## get undercloud ip and log into it
```
undercloud_ip=`virsh domifaddr ${undercloud_name} |grep ipv4 |awk '{print $4}' |awk -F"/" '{print $1}'`
ssh-copy-id ${undercloud_ip}
ssh ${undercloud_ip}
```

# on the undercloud

## Undercloud preparation
```
undercloud_name=`hostname -s`
undercloud_suffix=`hostname -d`
hostnamectl set-hostname ${undercloud_name}.${undercloud_suffix}
hostnamectl set-hostname --transient ${undercloud_name}.${undercloud_suffix}
```
Get the undercloud ip and set the correct entries in /etc/hosts, ie (assuming the mgmt nic is eth0):
```
undercloud_ip=`ip addr sh dev eth0 |grep "inet " |awk '{print $2}' |awk -F"/" '{print $1}'`
echo ${undercloud_ip} ${undercloud_name}.${undercloud_suffix} ${undercloud_name} >> /etc/hosts
```
### tripleo queens/current
```
tripeo_repos=`python -c 'import requests;r = requests.get("https://trunk.rdoproject.org/centos7-queens/current"); print r.text ' |grep python2-tripleo-repos|awk -F"href=\"" '{print $2}'|awk -F"\"" '{print $1}'`
yum install -y https://trunk.rdoproject.org/centos7-queens/current/${tripeo_repos}
tripleo-repos -b queens current
```

### OSP13
Register with Satellite (can be done with CDN as well)
```css
satellite_fqdn=satellite.englab.juniper.net
act_key=osp13
org=Juniper
yum localinstall -y http://${satellite_fqdn}/pub/katello-ca-consumer-latest.noarch.rpm
subscription-manager register --activationkey=${act_key} --org=${org}
```
## Install the undercloud
```
yum install -y python-tripleoclient tmux
su - stack
cp /usr/share/instack-undercloud/undercloud.conf.sample ~/undercloud.conf
openstack undercloud install

## NOTE: If you face any issues while configuring the undercloud node, check "/home/stack/.instack/install-undercloud.log" ## file for the installation related logs

source stackrc

#check status
systemctl list-units openstack-*

yum install -y openstack-utils
openstack-status

```

## forwarding
```
sudo iptables -A FORWARD -i br-ctlplane -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o br-ctlplane -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

## set overcloud nameserver
```
undercloud_nameserver=8.8.8.8
openstack subnet set `openstack subnet show ctlplane-subnet -c id -f value` --dns-nameserver ${undercloud_nameserver}
```

## add an external api interface
```
sudo ip link add name vlan720 link br-ctlplane type vlan id 720
sudo ip addr add 10.0.112.254/24 dev vlan720 #change IP to match external_api gateway
sudo ip link set dev vlan720 up
```

## Overcloud image download and upload to glance
```
mkdir images
cd images
```

### tripleo current

```
!!Obtain below images from Netronome archive!!

# curl -O https://images.rdoproject.org/queens/rdo_trunk/current-tripleo-rdo/ironic-python-agent.tar
# curl -O https://images.rdoproject.org/queens/rdo_trunk/current-tripleo-rdo/overcloud-full.tar
# tar xvf ironic-python-agent.tar
# tar xvf overcloud-full.tar
```

### OSP13
```
sudo yum install -y rhosp-director-images rhosp-director-images-ipa
for i in /usr/share/rhosp-director-images/overcloud-full-latest-13.0.tar /usr/share/rhosp-director-images/ironic-python-agent-latest-13.0.tar ; do tar -xvf $i; done
```

```
cd
openstack overcloud image upload --image-path /home/stack/images/
```
## Ironic preparation

### create list with ironic nodes (adjust!!!)
Use the ironic_node lists generated in a previous step
```
cd
cat << EOM > ironic_list
52:54:00:16:54:d8 control-1-at-5b3s30 10.87.64.31 control 16235
52:54:00:2a:7d:99 compute-1-at-5b3s30 10.87.64.31 compute 16230
EOM
```

### add overcloud VMs to ironic
```
ipmi_password=ADMIN
ipmi_user=ADMIN
while IFS= read -r line; do
  mac=`echo $line|awk '{print $1}'`
  name=`echo $line|awk '{print $2}'`
  kvm_ip=`echo $line|awk '{print $3}'`
  profile=`echo $line|awk '{print $4}'`
  ipmi_port=`echo $line|awk '{print $5}'`
  uuid=`openstack baremetal node create --driver ipmi \
                                        --property cpus=4 \
                                        --property memory_mb=16348 \
                                        --property local_gb=100 \
                                        --property cpu_arch=x86_64 \
                                        --driver-info ipmi_username=${ipmi_user}  \
                                        --driver-info ipmi_address=${kvm_ip} \
                                        --driver-info ipmi_password=${ipmi_password} \
                                        --driver-info ipmi_port=${ipmi_port} \
                                        --name=${name} \
                                        --property capabilities=profile:${profile},boot_option:local \
                                        -c uuid -f value`
  openstack baremetal port create --node ${uuid} ${mac}
done < <(cat ironic_list)

DEPLOY_KERNEL=$(openstack image show bm-deploy-kernel -f value -c id)
DEPLOY_RAMDISK=$(openstack image show bm-deploy-ramdisk -f value -c id)

for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node set $i --driver-info deploy_kernel=$DEPLOY_KERNEL --driver-info deploy_ramdisk=$DEPLOY_RAMDISK
done

for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node show $i -c properties -f value
done
```
### create list for computes with the following format
```
#MAC                      #NAME                      #IP           #PROFILE  #PORT
0c:c4:7a:83:00:0c compute-1 172.26.2.141 compute 623
0c:c4:7a:82:fd:a4 compute-2 172.26.2.142 compute 623

```

## add computes to ironic
```
ipmi_password=ADMIN
ipmi_user=ADMIN
while IFS= read -r line; do
  mac=`echo $line|awk '{print $1}'`
  name=`echo $line|awk '{print $2}'`
  kvm_ip=`echo $line|awk '{print $3}'`
  profile=`echo $line|awk '{print $4}'`
  ipmi_port=`echo $line|awk '{print $5}'`
  uuid=`openstack baremetal node create --driver ipmi \
                                        --property cpus=4 \
                                        --property memory_mb=16348 \
                                        --property local_gb=100 \
                                        --property cpu_arch=x86_64 \
                                        --driver-info ipmi_username=${ipmi_user}  \
                                        --driver-info ipmi_address=${kvm_ip} \
                                        --driver-info ipmi_password=${ipmi_password} \
                                        --driver-info ipmi_port=${ipmi_port} \
                                        --name=${name} \
                                        --property capabilities=profile:${profile},boot_option:local \
                                        -c uuid -f value`
  openstack baremetal port create --node ${uuid} ${mac}
done < <(cat BAREMETAL_LIST)

DEPLOY_KERNEL=$(openstack image show bm-deploy-kernel -f value -c id)
DEPLOY_RAMDISK=$(openstack image show bm-deploy-ramdisk -f value -c id)

for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node set $i --driver-info deploy_kernel=$DEPLOY_KERNEL --driver-info deploy_ramdisk=$DEPLOY_RAMDISK
done

for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node show $i -c properties -f value
done
```

### introspect the nodes
```
for node in $(openstack baremetal node list -c UUID -f value) ; do
  openstack baremetal node manage $node
done
openstack overcloud node introspect --all-manageable --provide
```

```
# monitor the progress of the introspection using below command from a different terminal
[stack@undercloud-director ~]$ sudo journalctl -l -u openstack-ironic-inspector -u openstack-ironic-inspector-dnsmasq -u openstack-ironic-conductor -f
```

## create the flavors
```
for i in compute-dpdk \
compute-sriov \
compute \
contrail-controller \
contrail-analytics \
contrail-database \
contrail-analytics-database; do
  openstack flavor create $i --ram 4096 --vcpus 1 --disk 40
  openstack flavor set --property "capabilities:boot_option"="local" \
                       --property "capabilities:profile"="${i}" ${i}
done
```

## create tht template copy
```
cp -r /usr/share/openstack-tripleo-heat-templates/ tripleo-heat-templates
git clone https://github.com/juniper/contrail-tripleo-heat-templates -b stable/queens
cp -r contrail-tripleo-heat-templates/* tripleo-heat-templates/
```

## Tripleo container management

```
newgrp docker
exit
su - stack
source stackrc
```

### Get and upload the containers
#### tripleo
```
openstack overcloud container image prepare \
  --namespace docker.io/tripleoqueens \
  --tag current-tripleo \
  --tag-from-label rdo_version \
  --output-env-file=~/overcloud_images.yaml

tag=`grep "docker.io/tripleoqueens" docker_registry.yaml |tail -1 |awk -F":" '{print $3}'`

openstack overcloud container image prepare --namespace docker.io/tripleoqueens --push-destination 10.0.110.3:8787 --output-env-file docker_registry.yaml --tag current-tripleo --tag-from-label rdo_version --output-images-file overcloud_containers.yaml

##^creates a template indicating from where images should be pulled(docker.io) and to where they should be pushed(10.0.110.3:8787)
```

#### OSP13
```
openstack overcloud container image prepare \
 --push-destination=192.168.24.1:8787  \
 --tag-from-label {version}-{release} \
 --output-images-file ~/local_registry_images.yaml  \
 --namespace=registry.access.redhat.com/rhosp13  \
 --prefix=openstack-  \
 --tag-from-label {version}-{release}  \
 --output-env-file ~/overcloud_images.yaml
```

#### Upload openstack containers
```
# openstack overcloud container image upload --config-file ~/local_registry_images.yaml
```
NOTE: At the time of this deployment the aforementioned command deleted the images after uploading them, use the script below if this is still the case:
```
# create_local_reg.sh
#!/bin/bash

if [ -z $1 ]; then echo specify registry file!; exit 1; fi

inputfile=$1

set -x
remote=`grep imagename $inputfile | head -1 | cut -d '/' -f1 | cut -d" " -f3`
local=10.0.110.3:8787

for image in `grep imagename $inputfile | cut -d '/' -f 2-3`
do
docker pull $remote/$image
docker tag $remote/$image $local/$image
docker push $local/$image
docker image rm $remote/$image
done

```
The last command takes a while.

# Deploy
Configure templates to match your env:
The ``templates/nic-configs`` contains the network config for the various
roles. Consult ``templates/environment.yaml`` for the detailed environment.

To check the status of overcloud deployment
```heat resource-list overcloud```

To check the status of individual resource
```heat resource-show overcloud <Resource>```

To delete the existing overcloud stack and re-deploy
```heat resource-show overcloud <Resource>```


##################################################

#### Optional: create Contrail container upload file for uploading Contrail containers to undercloud registry
In case the Contrail containers must be stored in the undercloud registry
```
cd ~/tripleo-heat-templates/tools/contrail
./import_contrail_container.sh -f container_outputfile -r registry -t tag [-i insecure] [-u username] [-p password] [-c certificate path]
```

Examples:
```
Pull from password protectet public registry:
./import_contrail_container.sh -f /tmp/contrail_container -r hub.juniper.net/contrail -u USERNAME -p PASSWORD -t 1234
#######################################################################
Pull from dockerhub:
./import_contrail_container.sh -f /tmp/contrail_container -r docker.io/opencontrailnightly -t 1234
#######################################################################
Pull from private secure registry:
./import_contrail_container.sh -f /tmp/contrail_container -r satellite.englab.juniper.net:5443 -c http://satellite.englab.juniper.net/pub/satellite.englab.juniper.net.crt -t 1234
#######################################################################
Pull from private INsecure registry:
./import_contrail_container.sh -f /tmp/contrail_container -r 10.0.0.1:5443 -i 1 -t 1234
#######################################################################
```

#### Optional: upload Contrail containers to undercloud registry
```
openstack overcloud container image upload --config-file /tmp/contrail_container
```


## overcloud config files
### nic templates
```
tripleo-heat-templates/network/config/contrail/compute-nic-config.yaml
tripleo-heat-templates/network/config/contrail/contrail-controller-nic-config.yaml
tripleo-heat-templates/network/config/contrail/controller-nic-config.yaml
```
[Advanced Network Configuration](docu/interfaces.md)
### overcloud network config
```
tripleo-heat-templates/environments/contrail/contrail-net.yaml
```
### overcloud service config
```
tripleo-heat-templates/environments/contrail/contrail-services.yaml
```

## deploy the stack
### tripleo upstream queens
```
. ~/stackrc
time openstack overcloud deploy --templates \
-e /usr/share/openstack-tripleo-heat-templates/environments/network-isolation.yaml \
-e /usr/share/openstack-tripleo-heat-templates/environments/docker.yaml \
-e /usr/share/openstack-tripleo-heat-templates/environments/enable-swap-partition.yaml \
-e /usr/share/openstack-tripleo-heat-templates/environments/enable-swap.yaml \
-e ~/contrail-tripleo-heat-templates/environments/contrail/contrail-plugins.yaml \
-e environment.yaml \
-e ~/docker_registry.yaml \
-e role_mappings.yaml \
-r roles_data.yaml \
--libvirt-type kvm \
--ntp-server ntp.is.co.za $*

```

# Post-deployment actions
## Preparation on the Undercloud
```
    COMPUTE_NODES=$(openstack server list -f json -c Networks -c Flavor | jq -r '.[] | select(.Flavor=="compute").Networks' | sed 's/ctlplane=//')

    for COMPUTE_NODE in ${COMPUTE_NODES}; do ssh-keyscan -H ${COMPUTE_NODE} >> ~/.ssh/known_hosts; done
    for COMPUTE_NODE in ${COMPUTE_NODES}; do scp -r post-deploy/ heat-admin@${COMPUTE_NODE}: ; done
```

## Enabling acceleration on a Compute node
```
# Disable DHCP on all unused interfaces::

    sudo ./post-deploy/fixup-ifcfg.sh

# Patch the Nova Compute docker::

    sudo ./post-deploy/patch-nova_compute.sh

# Enable the required repos and install the rpm packages::

    sudo ./post-deploy/enable-repos.sh
    sudo yum -y install kernel-devel-$(uname -r) kernel-headers-$(uname -r) ./post-deploy/rpms/*.rpm

# Build and install the required kernel modules::

    ./post-deploy/build-kmods.sh
    sudo ./post-deploy/install-kmods.sh

# Install the startup scripts and start the accelerated vRouter::

    sudo ./post-deploy/install-startup-scripts.sh
    sudo docker stop contrail_vrouter_agent
    sudo rmmod vrouter
    sudo /opt/netronome/bin/ns-vrouter-ctl start
    sudo ifup vhost0
    sudo ./post-deploy/update-config.sh
    sudo systemctl start virtio-forwarder
    sudo docker restart nova_libvirt
    sudo docker restart nova_compute
    sudo docker start contrail_vrouter_agent

# Check the status of the Tungsten Fabric services::

    sudo contrail-status
```

## Verification

To determine the Contrail UI endpoint, the listening port can be determined
by connecting via ssh to the Contrail Controller and inspecting the listening
services:

```
    (undercloud)# ssh heat-admin@$CONTRAIL_CONTROLLER
    (contrail-controller)# sudo ss -nlp | grep 8143
```

Please note that Firefox pins SSL certificates: it might be required to clear
the previously accepted self-signed certificate in order to establish a
connection.



# quick VM start
```
source overcloudrc
curl -O http://download.cirros-cloud.net/0.3.5/cirros-0.3.5-x86_64-disk.img
openstack image create --container-format bare --disk-format qcow2 --file cirros-0.3.5-x86_64-disk.img cirros
openstack flavor create --public cirros --id auto --ram 64 --disk 0 --vcpus 1
openstack network create net1
openstack subnet create --subnet-range 1.0.0.0/24 --network net1 sn1
nova boot --image cirros --flavor cirros --nic net-id=`openstack network show net1 -c id -f value` --availability-zone nova:overcloud-novacompute-0.localdomain c1
nova list
```

NOTE: Accelerated configs are not persistent across reboots..
### After reboot of computes*
```
    sudo docker stop contrail_vrouter_agent
    sudo rmmod vrouter
    sudo /opt/netronome/bin/ns-vrouter-ctl start
    sudo ifup vhost0
    sudo systemctl start virtio-forwarder
    sudo docker start contrail_vrouter_agent
```