We often get customer requests to deploy VMs without the guest agent, or disable the agent after deployment. Starting with version 2.2.32, WALinuxAgent contains support for both limited and disabled modes of execution.

### Requirements

- WALinuxAgent version 2.2.32 or higher
- Microsoft.Compute api version 2018-06-01 or higher

### Scenarios

1. Deploy a new virtual machine without the agent, using cloud-init support
1. Deploy a new virtual machine without the agent, without cloud-init support
1. Disable the agent on an existing virtual machine
1. Disable extension operations for an existing virtual machine

#### Cloud-init based deployments

Upcoming versions of cloud-init will support the Azure provisioning process without the need for WALinuxAgent at all. In these cases the agent does not need to be part of the image. As this becomes available we will provide more documentation on the specifics. 

#### Agent based deployments

If a virtual machine image contains WALinuxAgent 2.2.32 or higher, it is possible to provision the virtual machine with a flag which will disable the agent after provisioning. See [this example template](https://github.com/Azure/azure-rest-api-specs/blob/master/specification/compute/resource-manager/Microsoft.Compute/stable/2018-06-01/examples/CreateALinuxVmWithoutGuestAgent.json) which describes the usage of the `provisionVMAgent` flag.

```json
  "linuxConfiguration": {
    "provisionVMAgent": false
  },
```

Note that in this scenario, the agent usually runs as a system-managed service which restarts after process exit. In order to prevent endless agent restarts, the process will sleep indefinitely after provisioning is complete. After this happens you can stop/disable/remove the agent service as you see fit.