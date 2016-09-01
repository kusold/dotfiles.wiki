# Application Notes
## VirtualBox
### Use host's DNS
This is useful if you modify your `/etc/hosts` for whatever reason, and you want your VMs to use it.

```shell
$ VBoxManage modifyvm "VM Name" --natdnshostresolver1 on
```
