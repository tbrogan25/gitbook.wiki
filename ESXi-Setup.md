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

## VM Creation

VyOS Router & Firewall

