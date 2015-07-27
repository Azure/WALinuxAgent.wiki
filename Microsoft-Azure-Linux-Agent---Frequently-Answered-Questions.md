Microsoft Azure Linux Agent - Frequently Answered Questions


Revision History:

Revision 0.1 2015-6-10 Revised by: SuperScottz   Update: Drafted this version and added some questions.

-----------------------------------------------------------------------------------
Here are answers to questions we are frequently asked. If you have a question not addressed here, please 

submit it [here](https://github.com/Azure/WALinuxAgent/issues).

Contents

1. What is Azure Linux Agent?

   Answer: Azure Linux Agent is a software written in Python, and it manages Linux provisioning and VM interaction with the Windows Azure Fabric Controller.

2. Why name changed to Azure Linux Agent from Windows Azure Linux Agent?

   Answer: Microsoft changed the name of Windows Azure to Azure, so we did corresponding change for our project.

3. How does "waagent –deprovision" work?

   Answer: the **deprovision** option will clean the setting Azure Linux Agent did during provision included stopping waagent service, deleting all SSH host key pairs, deleting Cached DHCP leases, deleting Nameserver configuration in `/etc/resolv.conf`. And any config changes after provision will not be deleted or resumed during **deprovision**.