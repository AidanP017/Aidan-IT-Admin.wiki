# Purpose
TBA

# Changing The Server Name
In Server Manager, complete the following to change the server name:

* Click on **Local Server** on the left-hand side
* In the **System Properties** tab, click on the box labeled **Change...**
* * Type in the new name for the server
* * Click **OK**
* Restart the computer for the changes to take effect

# Adding Active Directory Domain Services
In Server Manager, complete the following to add Active Directory Domain Services to the system:

* Click on **Manage > Add Roles and Features** in the top-right corner
* Click **Next >** until you get to the **Server Roles** tab
* * Check off **Active Directory Domain Services**
* Click **Next >** until you reach the tab to confirm the installation
* Run the installation

# Installing Virito Drivers
In order to complete the subsequent tasks, you will need to install Virito drivers on the VM.

* Navigate to the D drive in File Explorer
* Launch **virtio-win-gt-x64**
* * Complete the installation wizard
* Launch **virtio win guest tool**
* * Complete the installation wizard

# Promoting the Server to a Domain Controller
To promote the server to a domain controller, click the flag with the yellow triangle up top, select to promote the server, and proceed through the steps.

* Add a new forest
* * Enter a domain name for it
* Skip the DNS options
* Allow the netBIOS name to generate before advancing to the next step
* Keep going until prompted to install
* Install and the server will automatically reboot.

# Helpful Resources
1. https://www.theknowledgeacademy.com/blog/windows-server-standard-vs-datacenter/
2. https://www.techtarget.com/searchdatacenter/tip/Top-4-advantages-of-a-command-line-interface