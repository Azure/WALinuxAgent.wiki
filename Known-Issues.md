# Ubuntu 15.10: No module named azurelinuxagent.agent

In Ubuntu15.10, waagent is installed with python3. However the default python interpreter is still python2. Currently we have the following workaround.
 
```
$python3 /usr/sbin/waagent <options>
```

