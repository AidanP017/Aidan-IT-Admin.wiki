# Purpose
For this lab, I set up my environments for my Windows Server, Windows 10, and Rocky Linux workstations. In addition, I created a domain controller on my Windows Server and connected the Windows 10 and Rocky Linux VMs to it and verified connectivity.

# Windows Server
## Changing The Server Name
In Server Manager, complete the following to change the server name:

* Click on **Local Server** on the left-hand side
* In the **System Properties** tab, click on the box labeled **Change...**
* * Type in the new name for the server
* * Click **OK**
* Restart the computer for the changes to take effect

## Adding Active Directory Domain Services
In Server Manager, complete the following to add Active Directory Domain Services to the system:

* Click on **Manage > Add Roles and Features** in the top-right corner
* Click **Next >** until you get to the **Server Roles** tab
* * Check off **Active Directory Domain Services**
* Click **Next >** until you reach the tab to confirm the installation
* Run the installation

## Installing Virito Drivers
In order to complete the subsequent tasks, you will need to install Virito drivers on the VM.

* Navigate to the D drive in File Explorer
* Launch **virtio-win-gt-x64**
* * Complete the installation wizard
* Launch **virtio win guest tool**
* * Complete the installation wizard

## Promoting the Server to a Domain Controller
To promote the server to a domain controller, click the flag with the yellow triangle up top, select to promote the server, and proceed through the steps.

* Add a new forest
* * Enter a domain name for it
* Skip the DNS options
* Allow the netBIOS name to generate before advancing to the next step
* Keep going until prompted to install
* Install and the server will automatically reboot.

Upon re-login, the netBIOS name should be visible before the username.

<img width="405" height="407" alt="image" src="https://github.com/user-attachments/assets/5939e7ab-0581-4b17-8067-44d75f6a1663" />

Proof of successful installation will also show the forest in **Active Directory Users and Computers** in Server Manager.

<img width="662" height="264" alt="image" src="https://github.com/user-attachments/assets/723dbc63-a12e-4006-a7d3-c639a460b1b2" />

## Adding a Domain Administrator
To add a domain administrator, navigate to **Active Directory Users and Computers** in Server Manager.

* Go to **Active Directory Users and Computers > "name_of_domain" > Users**
* Right-click on **Users** and go to **New > User**
* Give a password to the new user

<img width="499" height="432" alt="image" src="https://github.com/user-attachments/assets/2b4bfaa8-6f60-4e27-a813-11e81949bfc5" />

## Adding the User to a Group
To add the user to a group, make sure to reside in the same location as the previous task.

* Right-click on the user and select **Properties**
* Go to **Member Of**
* Click **Add...**
* In the objects box, enter the name of the group to add to the user
* Click **Check Names**
* Once it verifies, click **OK**
* Click **Apply**, then **OK**

# Windows 10
## Setting Up Windows 10 Pro
TBA

<img width="404" height="557" alt="image" src="https://github.com/user-attachments/assets/8a0f8ad8-8049-4479-9df2-ae57cb4dd368" />


# Rocky Linux
## Setting Up Rocky Linux
Login to the Rocky Linux VM and first add a new user: ```sudo adduser "name_of_new_user"```

Give the new user a password: ```sudo passwd "name_of_new_user"```

Finally, give the user sudo privileges: ```sudo usermod -aG wheel "name_of_new_user"```

sudo usermod -l <new_username> <old_username>

sudo hostnamectl set-hostname new-hostname

<img width="544" height="250" alt="image" src="https://github.com/user-attachments/assets/35acf931-f667-4382-893e-77b72ed18273" />

# Helpful Resources
1. https://www.theknowledgeacademy.com/blog/windows-server-standard-vs-datacenter/
2. https://www.techtarget.com/searchdatacenter/tip/Top-4-advantages-of-a-command-line-interface