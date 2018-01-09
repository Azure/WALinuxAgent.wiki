List of known issues:

<!-- TOC -->

- [2.2.19 - [ProtocolError] /var/lib/waagent/GoalState.1.xml is missing](#2219---protocolerror-varlibwaagentgoalstate1xml-is-missing)

<!-- /TOC -->

### 2.2.19 - [ProtocolError] /var/lib/waagent/GoalState.1.xml is missing

WireServer may reset the incarnation to an arbitrary value. The guest agent does not consider the incarnation value when determining the list of files to purge periodically. The purge process looks at the latest files as determined by an integer value. If the incarnation is reset, the agent must use the incarnation when considering the values to purge, but it does not. This the bug that causes this behavior.

The agent continually executes the following cycle.

Determine the latest incarnation from WireServer, and save it.
Purge the last 50 old files based on the highest integer value associated with the file name. (For example, GoalState.11.xml, has integer value 11.) If the value is reset to 1, and the latest integer value is 51, then 1 will be deleted by the purge process.

This cycle will repeat over and over again every three seconds.

It is sufficient to delete all of the files that would be purged to stop this behavior. The files on disk are simply a cache, and good for debugging. They are not needed by the agent. The list of files to be deleted under /var/lib/waagent match the following glob:

    *.[0-9]*.xml

To mitigate this issue, run the following command:

    sudo rm -f /var/lib/waagent/*.[0-9]*.xml

To run this mitigation via an extension:

    az vm extension set --resource-group rgName --vm-name vmName --name CustomScript --publisher  Microsoft.Azure.Extensions --version 2.0 --settings '{"commandToExecute": "rm -f /var/lib/waagent/*.[0-9]*.xml"}'

To run via PowerShell:

    Set-AzureRmVMExtension -ResourceGroupName <resourceGroupName> -VMName <vmName> -Location <location> -Publisher Microsoft.Azure.Extensions -ExtensionType CustomScript -Name CustomScript -TypeHandlerVersion 2.0 -SettingString '{"commandToExecute": "rm -f /var/lib/waagent/*.[0-9]*.xml"}'

You can also execute one of the above from [Cloud Shell](https://shell.azure.com/).

Then restart the agent; usually this command is similar to `sudo service walinuxagent restart`, but it depends on the Linux distribution. Also note that this issue may self-mitigate when a new goal-state is sent to the VM. This can be done by installing or updating an extension, adding/removing data disks, etc.

These self-mitigations should be considered temporary. Until the hotfix rolls out to the VM region, the condition may re-occur when the agent restarts, requiring the same mitigation.