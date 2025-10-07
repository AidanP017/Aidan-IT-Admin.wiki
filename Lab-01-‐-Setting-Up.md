# Purpose
For this lab, I set up my environments for my Windows Server, Windows 10, and Rocky Linux workstations. In addition, I created a domain controller on my Windows Server and connected the Windows 10 and Rocky Linux VMs to it and verified connectivity.
***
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
* Launch **virtio-win-guest-tools**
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
***
# Windows 10
## Installing Virito Drivers
For peace of mind, I also installed Virito drivers on this VM.

* Navigate to the D drive in File Explorer
* Launch **virtio-win-gt-x64**
* * Complete the installation wizard
* Launch **virtio-win-guest-tools**
* * Complete the installation wizard if necessary

## Configuring the DNS Server
Next, I configured the DNS server to point to the IP of the domain controller on my Windows Server VM.

The DNS server for the domain controller on the Windows Server can be found by:

* Opening **Server Manager**
* Navigating to **Tools > DNS**
* Navigating to **DNS > "name_of_your_domain" > Forward Lookup Zones > "name_of_your_domain"**
* Reading the **Data** column of the **Host (A)** record

Now on the Windows 10 VM:

* Open **Control Panel**
* Click **Network and Internet**
* Click **Network and Sharing Center**
* Click **Change adapter settings**
* Right-click the network connection (most likely Ethernet) and click **Properties**
* Highlight **Internet Protocol Version 4 (TCP/IPv4) from the list of items and select **Properties**
* Select to **Use the following DNS server addresses** and type in the IP of the domain controller
* Click **OK**
* Click **Close**

## Renaming the Computer and Joining the Domain
After editing the DNS server information, I renamed the computer and joined the domain using the same process:

* Open the System settings
* Go to the **About** tab
* Click **Advanced system settings**
* Go to the **Computer Name** tab
* Click **Change...**
* Enter the new computer name
* Select **Domain** under **Member of**
* Type the name of the domain on the Windows Server
* Click **OK**

If done successfully, you will be prompted to enter your credentials for the domain user on your Windows Server. You should then receive a message that welcomes you to the domain.

<img width="404" height="557" alt="image" src="https://github.com/user-attachments/assets/8a0f8ad8-8049-4479-9df2-ae57cb4dd368" />

On the Windows Server, you can verify connectivity by:

* Opening **Server Manager**
* Navigating to **Tools > Active Directory Users and Computers**
* Navigating to **Active Directory Users and Computers [name_of_your_domain] > "name_of_your_domain" > Computers**
***
# Rocky Linux
## Adding a New Administrative User
Login to the Rocky Linux VM and first add a new user: ```sudo adduser "name_of_new_user"```

Give the new user a password: ```sudo passwd "name_of_new_user"```

Finally, give the user sudo privileges: ```sudo usermod -aG wheel "name_of_new_user"```

## Changing the Hostname
To change the hostname is a simple process. Just enter the command ```sudo hostnamectl set-hostname new-hostname```.

Upon re-login, you should see the new hostname configured.

sudo usermod -l <new_username> <old_username>

## Installing Realmd
Realmd and its prerequisites were installed to allow the VM to join an Active Directory domain.

```sudo dnf install realmd oddjob oddjob-mkhomedir sssd adcli krb5-workstation``` (Enter Y or y for any prompts about the installation)

## Editing the DNS Server
Similar to the Windows 10 VM, you will need to change the DNS server on Rocky Linux to point to the IP of the domain controller on the Windows Server.

* Type in ```nmtui```
* * Use the keyboard for the following steps
* Select **Edit a connection**
* Select the Ethernet adapter that appears (likely will display as something comparable to **ens##**)
* Keep the IPv4 configuration set to **Automatic** and select **Show** to the right of it
* Enter the IP of the domain controller in the **DNS servers** box
* Go down to **OK** and select it
* Select **Back**
* Activate the connection if necessary
* Select **Quit**

> _Note:_ **nmtui** serves as another good way to edit the system hostname.

## Joining the Domain
To join the workstation to the domain:

* Enter the command ```realm discover name_of_your_domain``` to ensure you can find the domain
* Enter the command ```realm join -U name_of_domain_user name_of_your_domain``` to join the domain
* * Enter the password of the domain user when prompted

Refresh the **Active Directory Users and Computers** tab on your Windows Server to verify that the Rocky Linux VM has joined the domain.

<img width="544" height="250" alt="image" src="https://github.com/user-attachments/assets/35acf931-f667-4382-893e-77b72ed18273" />

# Troubleshooting

A minor issue that I encountered was incorrectly naming my new user for the purposes of this lab. To change the username of an existing user, I entered ```sudo usermod -l <new_username> <old_username>```.

A major issue that I encountered was being able to ping the domain from my Windows 10 and Rocky Linux workstations but not actually connect to it. The primary cause of my issue, which I suspected, was DNS. I resolved my issue by verifying the IP address of the domain controller in Server Manager according to the Data column of the Host (A) record for the Windows Server. When I configured the DNS server on both workstations to this IP, the issue was finally resolved.

# Helpful Resources
1. https://www.theknowledgeacademy.com/blog/windows-server-standard-vs-datacenter/
2. https://www.techtarget.com/searchdatacenter/tip/Top-4-advantages-of-a-command-line-interface