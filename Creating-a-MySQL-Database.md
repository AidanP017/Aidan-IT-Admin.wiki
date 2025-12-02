# Purpose
On my Windows Server VM, I installed MySQL and other necessary components to create a database that includes an index about Champlain housing.
***
# Downloading Visual Studio
First, I downloaded [Visual Studio](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-160#latest-supported-redistributable-version) on my Windows Server which is commonly required to use MySQL.

The installer was run as normal with the default options.
***
# Downloading MySQL
Next, I downloaded the [MySQL Server MSI Installer](https://dev.mysql.com/downloads/mysql/8.0.html) on my Windows Server. For this assignment, I downloaded version 8.0.44 of MySQL.

When running the installer, I configured the following:

* Select "Custom" for the installation option.
* From the “Available Products” box, select “MySQL Server 8.0.44 - X64”, “MySQL Workbench 8.0.44 - X64”, and “MySQL Shell 8.0.44 - X64”.
* Use the default **Type** and **Networking** configurations.

<img width="775" height="582" alt="image" src="https://github.com/user-attachments/assets/a0a5ec97-c2ce-4218-8291-6b42f9613604" />

* Use "strong password encryption" for authentication.
* Create a root user password.
* Use the default Windows Service options.
* Grant full Server File Permissions (top option).
* Complete the rest of the installation.
***
# Editing the System Environment Variables
After installing MySQL, copy its **bin** folder path and add it to the "System variables" box in the settings for the system environment variables. This will ensure that MySQL can be launched.

* Open the System Environment Variables settings.
    * Select the "Environment Variables..." box.
    * In the "System variables" box, select the "Path" variable and edit it.
    * Add a new path and paste the path of the bin folder.

<img width="760" height="717" alt="image" src="https://github.com/user-attachments/assets/eb5b2a91-9ae2-4f36-a0c1-a657d8af99c0" />

***
# Running MySQL
As an administrator, open a command prompt and verify that MySQL has been successfully installed on the system.

<img width="688" height="170" alt="image" src="https://github.com/user-attachments/assets/908a0d3f-1498-4903-8e3a-f39750c95cc8" />

Open a MySQL session as the root user using the command ```mysql -u root -p```. You will be prompted to enter your root password.

<img width="773" height="442" alt="image" src="https://github.com/user-attachments/assets/9148bafa-c78d-4b94-8a78-04bf633f4b8d" />

Using the ```show databases``` command, you can view the databases that currently exist within the server.

<img width="433" height="215" alt="image" src="https://github.com/user-attachments/assets/c6a1adae-f832-4d3e-9dde-c198a4e0d2c2" />

## Creating a Database
For the purposes of this assignment, I created a database named "champlain_housing" that acts as an index for housing options available to Champlain students.

```create database Champlain_Housing;```

> Note: Semicolons are important characters for working with MySQL since they function as deliminators and terminators of statements. In other words, they indicate to the MySQL client program that a single statement has ended and is ready to be processed by the server.

