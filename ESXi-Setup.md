Setup of the ESXi server used for personal projects is detailed here.

## ESXi Installation

To download an official ESXi ISO, I created a VMWare Customer Connect account. This account provides product downloads, such as an ESXi ISO, but only for a free trial. I downloaded the ESXi 7.0 ISO image for a 60-day free trial.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/9ec3f094-a9cf-4690-8bc8-70e4f245113b)

Because I needed more than 60 days, I used a license key for ESXi 7.0 Enterprise Plus key found on [GitHub](https://gist.github.com/CHSuworatrai/dcc0c625183202b2065aeab623356d50):

``JJ2WR-25L9P-H71A8-6J20P-C0K3F``

More on implementing that license key later. I created a bootable USB from the ISO with Rufus, then plugged it into the server and booted to it. Installation succeeded and I set the `root` account's password. After the successful installation, I configured a static IP address and hostname in the System Configuration.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/bec80df3-18d3-4c67-86e8-ae382624d779)

Then I could access the ESXi server from the browser via its IP address. In this case, it's: ``192.168.1.158``.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/5ed78b10-5847-4559-a605-7257d1255d33)

To implement that official license key mentioned earlier, navigate to **Manage > Licensing**, then assign and "check" the license to apply it.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/e95d7313-f628-495f-9411-f343bdc4da87)

## Datastores & ISOs

Next I need to create a datastore, a repository where virtual machines will be stored. Datastores use the proprietary vSphere Virtual Machine File System, or VMFS, which is optimized for storing virtual machines. Although this datastore will only encompass the server's local storage, datastores can span multiple physical drives and their capacity can actively be increased to adjust for necessary storage.

I navigated to the **Storage** menu and selected **New datastore**.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/64c04e22-3252-4eab-afa7-2fd52b4a7b4e)

I created a new VMFS datastore, named it accordingly (vm-datastore), then selected to fill the remaining disk space with the VMFS.

Now the datastore needs to fulfill its purpose: store some ISOs. But first I need to access the ESXi server via SSH instead of using the physical terminal; ESXi servers will likely be stored in datacenters that are inaccessible by humans, anyway. To enable SSH, simply navigate to **Actions > Services > Enable SSH**.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/622502da-7f6f-4065-a6d4-bc73642d95fc)

``ssh root@192.168.1.158``

![image](https://github.com/tbrogan25/gitbook/assets/89802481/2079165c-d3b4-4807-af17-e292f96e4b76)

I could then see the directory structure of the datastore I created: ``/vmfs/volumes/[datastore-name]``.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/b6662728-de0a-44f9-8fc3-4b17d9d112ef)

I created a subdirectory called ``ISOs`` where I pulled an ISO for a VyOS router/firewall, only after enabling HTTP through the server's firewall.

```
esxcli network firewall ruleset set -e true -r httpClient
wget [ISO link] --no-check-certificate
```

![image](https://github.com/tbrogan25/gitbook/assets/89802481/673b3763-0464-4934-8b6f-c11b32ec6af9)

![image](https://github.com/tbrogan25/gitbook/assets/89802481/889bdd10-5182-45fd-9380-dc7498d4ca4b)

## Networking

Before I can utilize the ISO to create a new virtual machine, I need to create a private virtual network for the VMs. To do so, I need to create a "virtual switch," or vSwitch, and then create a port group. A port group is a logical grouping of switch ports that defines network settings and policies for all virtual network adapters (vNICs) connected to the given ports. Each port group is assigned a network name to differentiate it from other port groups and networks. 

There was an existing vSwitch called ``vSwitch0``, where the physical network adapter was connected to, ``vmnic1``. This is the destination for all outbound virtual connections. Additionally there was an existing port group attached to the vSwitch, the ``VM Network``. The ``VM Network`` is the pre-existing virtual network that provides network connectivity for ESXi VMs. 

I noticed that both the ``VM Network`` and my physical LAN share the same address space, and that VMs on that network could be pinged from my physical laptop. Because of this overlap in IP addresses, I need to create a separate port group/virtual network with its own address space, so my VMs don't continue to exhaust my home IP addresses.

The theme of this new network will be related to monkeys, so I created a vSwitch called ``monkey-switch1`` and then a port group called ``monkey-network`` attached to that same vSwitch. To create a new vSwitch, I navigated to the **Networking** menu, selected the **Virtual switches** tab, and selected **Add standard virtual switch**. I named it and removed the **Uplink 1** option, as I will create a virtual router that will take care of static routes for outbound traffic. 

![image](https://github.com/tbrogan25/gitbook/assets/89802481/c8d2f312-ee02-4292-ab13-b5fe4d0abe92)

Next, I selected the **Port groups** tab and created the corresponding port group for my VMs: ``monkey-network``. Make sure to assign it to the correct vSwitch.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/4001104d-cf46-4a0b-ae9c-85cb7af0623e)

## VM Creation

Now with the ISO in the datastore, I can create and configure an accessible virtual machine within the ESXi browser client. Because I need a router to connect the ``monkey-network`` to the ``VM Network`` for future VMs to have Internet connectivity, a VyOS router/firewall will be the first VM. This is the ISO I pulled from the Internet earlier. Navigate to **Virtual Machines > Create a virtual machine** and enter its unique name (monkey-vyos), the guest OS family and version, the datastore to install on, the specific datastore ISO file to install from, and the virtual hardware settings.

I left the default hardware settings but made sure to create another network adapter (as this is a router), and configured the first NIC to be on the ``VM Network`` and the second to be on the ``monkey-network``.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/9f1c872f-e302-49d7-ab3a-b82201b17131)

Also make sure that the VM is thin provisioned instead of thick provisioned, which means that it will only take the storage that it needs instead of automatically taking the maximum possible amount of storage it could need. This will save space in the long run. Change this setting under the **Hard disk** settings. 

![image](https://github.com/tbrogan25/gitbook/assets/89802481/2cf96861-455c-47c1-870b-a0a82025808b)

Now I can power on the VM! Simply navigate to the VM and select **Power on**. 

![image](https://github.com/tbrogan25/gitbook/assets/89802481/c65cb02b-ab88-4157-b7ed-3e90b2d1d1a3)

Once powered on, I can select **Console** to open the VM window in a new window or tab. 

![image](https://github.com/tbrogan25/gitbook/assets/89802481/9fe6fd4d-0fb3-4d5d-8549-a15384282ca3)

![image](https://github.com/tbrogan25/gitbook/assets/89802481/a4252781-20b3-46be-9f8b-a787eb2beb68)

## VyOS Configuration

VyOS is an open source networking OS based on Debian Linux that includes a free routing platform. It is commonly used as a router and firewall platform.

Once powered on, use the following command to begin the installation:

``install image``

Press **Enter** to select the default options, then when finished, ``reboot``.

In summary, I configured both VyOS network adapters, created a static route for outbound Internet connectivity from the ``monkey-network``, configured DNS forwarding, and NAT.

```
configure
# Assign IP addresses and descriptions to both network adapters
set interfaces ethernet eth0 description 'VM Network'
set interfaces ethernet eth0 address 192.168.1.2/24
set interfaces ethernet eth1 description 'monkey-network'
set interfaces ethernet eth1 address 10.0.1.1/24
# Route traffic from all networks to the Internet via the LAN gateway
set protocols static route 0.0.0.0/0 next-hop 192.168.1.1
set system name-server 192.168.1.1
# NAT from the monkey-network to the VM Network
set nat source rule 10 description "MONKEY TO VM NETWORK"
set nat source rule 10 source address 10.0.1.0/24
set nat source rule 10 translation address masquerade
# DNS forwarding from the monkey-network to the VM Network
set service dns forwarding listen-address 10.0.1.1
# Set system hostname
set system host-name monkey-vyos
# Reboot
reboot
commit
save
exit
```

The VyOS router can now ping the Internet via IP address and DNS name.

![image](https://github.com/tbrogan25/gitbook/assets/89802481/3b87c46b-d0c8-44d0-bb7f-256765f23224)

Create a snapshot at **Virtual Machines > Snapshots > Take snapshot**

![image](https://github.com/tbrogan25/gitbook/assets/89802481/6b042bee-f718-4a21-935b-c0363493f42c)

![image](https://github.com/tbrogan25/gitbook/assets/89802481/d076c1b4-3789-4b29-ad1a-877280c03b24)

## Summary

I successfully created and configured an ESXi server that is now hosting a virtual router and an entire virtual network, which is ready for the implementation of more virtual machines. 

![image](https://github.com/tbrogan25/gitbook/assets/89802481/aa84e7fb-ab7c-40e5-836b-2bb981d45277)








