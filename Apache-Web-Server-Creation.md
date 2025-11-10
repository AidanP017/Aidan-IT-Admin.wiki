# Purpose
For this assignment, I created an Apache web server on my Rocky Linux VM to access using my Windows Server VM. This web server hosts a backup repository of my GitHub wiki for this internship.

# Installing Apache
If not already installed, I installed Apache on my Rocky Linux VM.

```
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
```
***
# Configuring the Firewall
After installing Apache, I added the TCP ports 80 and 443 to the firewall if not added already.

```
sudo firewall-cmd --add-port 80/tcp
sudo firewall-cmd --add-port 443/tcp
sudo firewall-cmd --reload
```
***
# Testing Access
By navigating to my Rocky Linux VM's IP address in a browser, I verified that I could access the web server. This was the home page that I created using an **index.html** file.

<img width="1263" height="790" alt="image" src="https://github.com/user-attachments/assets/6e2bb654-55be-4db8-b624-9e0355619a5a" />

***
# index.html
The **index.html** file acted as the home page for my web server. It reflects the home page for my GitHub wiki by including a description and an index for quick navigation.

Although not the full file, this is a snippet of what I created.

<img width="1260" height="539" alt="image" src="https://github.com/user-attachments/assets/04fabf1e-6df9-4002-bb7a-e66e1a4585f1" />

***
# entries Folder
In the **/var/www/html** directory, I created a folder called **entries** that contained all of the HTML files for each of my wiki entries.

<img width="1173" height="142" alt="image" src="https://github.com/user-attachments/assets/288dcccb-02c6-4da9-a352-5f0ad9eefefd" />

***
## apache.html
...
***
## exploit.html
...
***
## lab1.html
...
***
## lab2.html
...
***
## lab3.html
...
***
## ninjaone.html
...
***
## packet_tracer.html
...

https://www.w3schools.com/html/html_tables.asp
https://www.w3schools.com/html/html_table_borders.asp
https://www.w3schools.com/html/html_table_padding_spacing.asp
***
## tickets.html
...
***
## troubleshooting.html
...