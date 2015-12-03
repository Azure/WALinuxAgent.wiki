# Ubuntu 15.10: No module named azurelinuxagent.agent

In Ubuntu15.10, waagent is installed with python3. However the default python interpreter is still python2. Currently we have the following workaround.
 
$python3 /usr/sbin/waagent <options>

We are going to fix it in next version. 

Please don’t use “waagent2.0”. It is put there for backward compatibility of old extensions. After we updated all extensions, we will remove it.