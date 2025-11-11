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
This file reflected the wiki entry for this assignment.
TBA
***
## exploit.html
This file reflected my wiki entry for [Exploiting Automation of System Updates](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Exploiting-Automation-of-System-Updates). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>``` and ```<h2>```, bold text with ```<b>```, code blocks with ```<pre><code>```, paragraphs with ```<p>```, and numbered lists with ```<ol>``` and ```<li>```.

<img width="1237" height="710" alt="image" src="https://github.com/user-attachments/assets/f3ab0cf1-35b8-43fc-82a1-4f5348afbe41" />

<img width="1267" height="670" alt="image" src="https://github.com/user-attachments/assets/b5a924f9-6c00-4833-bba5-f3e9ad831246" />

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