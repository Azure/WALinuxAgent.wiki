The command `waagent -version` displays output similar to the
following.

```shell
# sudo waagent -version
WALinuxAgent-2.2.20 running on ubuntu 16.04
Python: 3.5.2
Goal state agent: 2.2.26
```

> NOTE: waagent is typically located in /usr/sbin.

Two verisons are displayed:

 1. WALinuxAgent-x.x.xx
 1. Goal state agent: x.x.xx
 
The agent is split into two parts.

 1. Provision / Daemon which is *WALinuxAgent-x.x.xx*
 2. Extension Handler which is *Goalstate agent: x.x.xx*
 
WALinuxAgent-x.x.xx represents the Provision / Daemon part.  This
version ships with the Distro, and is not upgraded except by the Distro's
package manager.  The version can be queried using the distro's package manager.

 1. `yum list WALinuxAgent` for CentOS and RHEL
 1. `apt list WALinuxAgent` for Debian and Ubuntu
 1. `zypper info python-azure-agent` for SuSE
 
Provision is responsible for provisioning the VM.  The agent will
configure the user name and password (or SSH key), and signal Azure
that provisioning has completed.

Daemon is responsible for ensuring the Extension Handler is always
running. If the Extension Handler process dies, the Daemon will
automatically restart it.

Extension Handler is responsible for managing extensions and reporting VM
status.  Extension Handler is auto-upgraded by default as new releases
roll out.  This is controlled via the configuration option
`AutoUpdate.Enabled` in /etc/waagent.conf.  A value of 'y' enables
auto-update (the default), and 'n' disables it.  The core
functionality of the agent is contained in Extension Handler, which is
why we encourage users to maintain an up to date version.

> NOTE: distros control the setting of this flag, and not all distros
> default to a value of 'y'.

The relationsip between Daemon and Extension Handler can be see using
the `ps` command.

```shell
# ps -ef | grep -i agent
root       2058      1  0 04:49 ?        00:00:00 /usr/bin/python -u /usr/sbin/waagent -daemon
root       2063   2058  2 04:49 ?        00:08:21 python -u bin/WALinuxAgent-2.2.25-py2.7.egg -run-exthandlers
```

Please review the [Configuration][Configuration] section of the
documentation to learn more about /etc/waagent.conf and the options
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
