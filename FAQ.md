List of frequently asked questions:

<!-- TOC -->

- [What does "goal state agent" mean in "waagent version" output?](#what-does-goal-state-agent-mean-in-waagent---version-output)
- [How does auto-update work for the Extension Handler?](#how-does-auto-update-work-for-the-extension-handler)
- [AutoUpdate.Enabled vs AutoUpdate.UpdateToLatestVersion](#autoupdateenabled-vs-autoupdateupdatetolatestversion)
- [Can I change the Python version used to start the Agent?](#can-i-change-the-python-version-used-to-start-the-agent)

<!-- /TOC -->

### What does "Goal state agent" mean in "waagent --version" output?

The command `waagent --version` displays output similar to the
following.

```shell
# sudo waagent -version
WALinuxAgent-2.2.20 running on ubuntu 16.04
Python: 3.5.2
Goal state agent: 2.2.26
```

*NOTE*: waagent is typically located in /usr/sbin.

Two versions are displayed:

 1. WALinuxAgent-x.x.xx
 1. Goal state agent: x.x.xx
 
The agent is split into two parts.

 1. Provision handler and daemon which is *WALinuxAgent-x.x.xx*
 2. Extension handler which is *Goalstate agent: x.x.xx*
 
WALinuxAgent-x.x.xx represents provisioning and daemon.  This
version ships with the image, and is not upgraded except by the 
package manager.  The version can be queried using the package manager.

 1. `yum list WALinuxAgent` for CentOS and RHEL
 1. `apt list WALinuxAgent` for Debian and Ubuntu
 1. `zypper info python-azure-agent` for SuSE
 
During provisioning, the agent will configure the user name and 
password (or SSH key), and signal Azure that provisioning has completed.

The daemon is responsible for ensuring the extension handler is always
running. If the extension handler process dies, the daemon will
automatically restart it.

The extension handler is responsible for managing extensions and reporting VM
status.  Extension Handler is auto-upgraded by default as new releases
roll out.  This is controlled via the configuration option
`AutoUpdate.Enabled` in `/etc/waagent.conf`.  A value of 'y' enables
auto-update (the default), and 'n' disables it.  The core
functionality of the agent is contained in the extension handler, which is
why we encourage users to maintain an up to date version.

*NOTE*: distro vendors control the setting of this flag, and not all distros
default to a value of 'y'.

The relationship between the daemon and extension handler can be see using
the `ps` command.

```shell
# ps -ef | grep -i agent
root       2058      1  0 04:49 ?        00:00:00 /usr/bin/python -u /usr/sbin/waagent -daemon
root       2063   2058  2 04:49 ?        00:08:21 python -u bin/WALinuxAgent-2.2.25-py2.7.egg -run-exthandlers
```

Please review the [Configuration][Configuration] section of the
documentation to learn more about `/etc/waagent.conf` and the options
available.

~~~
AutoUpdate.Enabled Type: Boolean Default: y
Enable or disable auto-update for goal state processing; default is enabled.
~~~

Please review
the [How to update the Azure Linux Agent on a VM][Update] to learn
more about keeping your agent up to date.


[Configuration]: https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux#configuration
[Update]: https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/update-linux-agent

### How does auto-update work for the Extension Handler?

The Daemon is tasked with ensuring the continuous operation of the Extension Handler, and Extension Handler initiation depends on the value of AutoUpdate.Enabled.

_AutoUpdate.Enabled=y_</br>
1. Daemon picks up the highest version downloaded in the VM and starts that version of the Extension Handler.
2. The Extension Handler periodically checks for updates. Upon detection, it downloads the latest version and exits the process.

_AutoUpdate.Enabled=n_</br>
1. The Daemon picks up the version shipped with the image and starts that version of the Extension Handler.
2. The Extension Handler does not check for updates to download the latest version.

*New VMs*: New VMs initially start with the shipped version. Upon startup, if a higher version is available, the Extension Handler will promptly download and Daemon will install it.

*Existing VMs*: Existing VMs also periodically check for Extension Handler updates. Upon detection of an update, it will be downloaded and installed.

*NOTE*:
The version shipped with the image is managed by distro owners, and we do not have control over it.

### AutoUpdate.Enabled vs AutoUpdate.UpdateToLatestVersion

Both flags are intended to control the auto-update for the Extension Handler, but there is a crucial difference in behavior:

_AutoUpdate.Enabled:_<br/>
If set to 'n', it will roll back to the version shipped with the image. The flag is retained for legacy purposes. If the version shipped with the image is below 2.10.0.8, this flag will be used for the first agent update. Once the agent is updated to version 2.10.0.8 or higher, the new flag, AutoUpdate.UpdateToLatestVersion, takes effect.

_AutoUpdate.UpdateToLatestVersion:_<br/>
If set to 'n', it will not update to the latest version but will not roll back to the version shipped with the image.
Introduced to address the need for users who want to control updates and stay on their current version until they choose to update.
This flag takes effect from version 2.10.0.8 and higher.

Example, `waagent --version`, see more information on agent version [FAQ](https://github.com/Azure/WALinuxAgent/wiki/FAQ#what-does-goal-state-agent-mean-in-waagent---version-output).
```shell
WALinuxAgent-2.2.53 running on ubuntu 18.04
Python: 3.8.2
Goal state agent: 2.2.53
```

Assuming the version shipped with the image is 2.2.53, and the latest published version is 2.10.0.8, since the initial agent version is below 2.10.0.8, it will adhere to the existing flag behavior.


`AutoUpdate.Enabled=y`<br/>
Update to the latest version (2.10.0.8)

`AutoUpdate.Enabled=n`<br/>
Roll back to the version (2.2.53)

Now, if the latest version installed on the VM is 2.10.0.8 and we publish a new version, say 2.11.0.0

`AutoUpdate.Enabled=y and AutoUpdate.UpdateToLatestVersion=y`<br/>
Update to the latest version (2.11.0.0)

`AutoUpdate.Enabled=y and AutoUpdate.UpdateToLatestVersion=n`<br/>
Stay on latest installed version on the vm (2.10.0.8)

`AutoUpdate.Enabled=n and AutoUpdate.UpdateToLatestVersion=y|n`<br/>
Roll back to the version (2.2.53)

This distinction allows users to have more control over updates, facilitating choices based on their preferences.

### Can I change the Python version used to start the Agent?

The Agent is preinstalled in most of the images in the Azure Marketplace. The image publishers decide what version of Python and the Agent are installed on each image. 

We do not recommend changing that Python version on production systems and doing so is not officially supported. A particular version of the Agent may be incompatible with a version of Python newer than the version that was pre-installed on the image and as a result, the Agent may not be fully functional.

For test systems, you can try copying the azurelinuxagent modules from site packages into the new Python version. Although not officially supported, this approach usually works.