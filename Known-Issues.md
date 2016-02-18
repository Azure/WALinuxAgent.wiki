## <a name="contents">Contents</a>
[Mitigate agent crash](#mitigate_agent_crash)

[Ubuntu 15.10: No module named azurelinuxagent.agent](#ubuntu_module_not_found)

[Ubuntu: "apt-get install ubuntu-desktop" uninstalls waagent](#ubuntu_desktop)

## <a name="mitigate_agent_crash">Mitigate agent crash</a>
If rare case, Linux agent may encounter unhandled error and exit accidently. There are several ways to mitigate this. In future version, we will implement auto-restart in agent itself. Till then, you could use the following method to mitigate this.

### Ubuntu 12.04, 14.04, 14.10
In those distros, upstart is used and it supports auto restart. You could replace file ```/etc/init/walinuxagent``` with following content.
```
description "Windows Azure Linux agent"
author "Ben Howard <ben.howard@canonical.com>"
#modified by Aaron Lager <aaron.lager@gmail.com> to add respawning with time delay

start on runlevel [2345]
stop on runlevel [!2345]

#respawn if died of unnatrual cuases
#try 10 times within 100 seconds, then give up
respawn
respawn limit 10 100

#this little bit, slows down the respawinging process
env SLEEP_TIME=1
post-stop script
    goal=`initctl status $UPSTART_JOB | awk '{print $2}' | cut -d '/' -f 1`
    if [ $goal != "stop" ]; then
        sleep $SLEEP_TIME
        NEW_SLEEP_TIME=`expr 2 * $SLEEP_TIME`
        if [ $NEW_SLEEP_TIME -ge 60 ]; then
            NEW_SLEEP_TIME=60
        fi
        initctl set-env SLEEP_TIME=$NEW_SLEEP_TIME
    fi
end script


pre-start script

    [ -r /etc/default/walinuxagent ] && . /etc/default/walinuxagent

    if [ "$WALINUXAGENT_ENABLED" != "1" ]; then
        stop ; exit 0
    fi

    if [ ! -x /usr/sbin/waagent ]; then
        stop ; exit 0
    fi

    #Load the udf module
    modprobe -b udf

end script

exec /usr/sbin/waagent -daemon

```
Thanks @alager for providing this [mitigation](https://github.com/Azure/WALinuxAgent/issues/95#issuecomment-161104358).

### CentOS
In CentOS, sysV is used and it doesn't support auto restart. You could create a crontab job to do auto restart.

1. Create a script file ```waagent-autorestart.sh```

    ```
    #!/bin/sh

    ps -ef | grep "python /usr/sbin/waagent -daemon" | grep -v grep > /dev/null

    if [ $? != 0 ]
    then
            /etc/init.d/waagent restart > /dev/null
    fi
    ```

1. Change file mode to 500.

    ```
    $chmod 500 waagent-autorestart.sh
    ```
2. Create a crontab job under root privilege.

    ```
    sudo crontab -e
    ```

3. In the crontab editor, input the following line, replace the path and save.

    ```
    0 * * * * <path-to-your-script>/waagent-autorestart.sh
    ```
The above crontab job will check waagent process every hour. If it is not running, script will restart it.

[Back to top](#contents)

## <a name="ubuntu_module_not_found">Ubuntu 15.10: No module named azurelinuxagent.agent</a>

In Ubuntu15.10, waagent is installed with python3. However the default python interpreter is still python2. Currently we have the following workaround.
 
```
$python3 /usr/sbin/waagent <options>
```
[Back to top](#contents)

## <a name="ubuntu_desktop">Ubuntu: apt-get install ubuntu-desktop uninstalls waagent</a>

If customers want to install the desktop in the Ubuntu Azure VM,  "apt-get install ubuntu-desktop" will uninstall waagent.

The workaround:
Create a file called “/etc/apt/preferences.d/network-manager” with the following contents:
```
Package: network-manager
Pin: origin ""
Pin-Priority: -1
```
Now `apt-get install gnome-desktop` will work fine and won't remove walinuxagent.

