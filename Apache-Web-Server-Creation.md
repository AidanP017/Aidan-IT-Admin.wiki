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
This file reflected the wiki entry for this assignment. This file will be fully elaborated on once other relevant entries have been added to and finalized for the web server.
***
## exploit.html
This file reflected my wiki entry for [Exploiting Automation of System Updates](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Exploiting-Automation-of-System-Updates). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>``` and ```<h2>```, bold text with ```<b>```, code blocks with ```<pre><code>```, paragraphs with ```<p>```, and numbered lists with ```<ol>``` and ```<li>```.

<img width="1237" height="710" alt="image" src="https://github.com/user-attachments/assets/f3ab0cf1-35b8-43fc-82a1-4f5348afbe41" />

<img width="1267" height="670" alt="image" src="https://github.com/user-attachments/assets/b5a924f9-6c00-4833-bba5-f3e9ad831246" />

***
## lab1.html
This file reflected my wiki entry for [Lab #1: Setting Up](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Lab-%231:-Setting-Up). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>``` and ```<h2>```, bullet lists with ```<ul>``` and ```<li>```, bold text with ```<b>```, paragraphs with ```<p>```, and code blocks with ```<pre><code>```.

<img width="1255" height="705" alt="image" src="https://github.com/user-attachments/assets/e725df32-080d-4e23-89b9-e4d546d9e21c" />

<img width="1236" height="671" alt="image" src="https://github.com/user-attachments/assets/34b470bc-3852-4c02-8510-47e1b14ac140" />

***
## lab2.html
This file reflected my wiki entry for [Lab #2: PowerShell](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Lab-%232:-PowerShell). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>```, code blocks with ```<pre><code>```, bold text with ```<b>```, and paragraphs with ```<p>```.

<img width="1250" height="711" alt="image" src="https://github.com/user-attachments/assets/b1c5139d-dc32-4514-8042-2457c40a751e" />

<img width="1245" height="664" alt="image" src="https://github.com/user-attachments/assets/b55dfa82-13c2-424e-a778-c7d9d197bf32" />

***
## lab3.html
This file reflected my wiki entry for [Lab #3: Certificate Authority](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Lab-%233:-Certificate-Authority). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>```, bullet lists with ```<ul>``` and ```<li>```, bold text with ```<b>```, paragraphs with ```<p>```, and code blocks with ```<pre><code>```.

<img width="1252" height="706" alt="image" src="https://github.com/user-attachments/assets/7b9dbdee-5e3f-4b44-ac84-e449eb7ac606" />

<img width="1254" height="655" alt="image" src="https://github.com/user-attachments/assets/04768d0a-54c5-4809-96d9-a1bd1002c8c4" />

***
## mysql.html
This file reflected my wiki entry for [Creating a MySQL Database](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Creating-a-MySQL-Database). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>```, ```<h2>```, and ```<h3>```; bold text with ```<b>```; code blocks with ```<pre>``` and ```<code>```; and bullet lists with ```<ul>``` and ```<li>```.

<img width="1573" height="882" alt="image" src="https://github.com/user-attachments/assets/bda1cd83-1b4e-458a-b335-09a0311152e4" />

<img width="1588" height="838" alt="image" src="https://github.com/user-attachments/assets/e6b86717-9076-4a60-932f-de9209b505b1" />

***
## ninjaone.html
This file reflected my wiki entry for [NinjaOne RRM](https://github.com/AidanP017/Aidan-IT-Admin/wiki/NinjaOne-RRM). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>``` and numbered lists with ```<ol>``` and ```<li>```. 

<img width="1254" height="523" alt="image" src="https://github.com/user-attachments/assets/44cb6376-61fe-4fcf-a5af-0675694c2a65" />

<img width="1260" height="295" alt="image" src="https://github.com/user-attachments/assets/724f7651-971c-4a48-87de-cb6c79f0cc65" />

***
## packet_tracer.html
This file reflected my wiki entry for [Packet Tracer](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Packet-Tracer). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>``` and ```<h2>```; paragraphs with ```<p>```; table construction with ```<table>, <tr>, <th>```; bullet lists with ```<ul>``` and ```<li>```, and code blocks with ```<pre><code>```. Creating a table from HTML syntax was very insightful and useful for consolidating my network assignments.

<img width="1250" height="712" alt="image" src="https://github.com/user-attachments/assets/b4ada756-7f08-4036-857a-f996e9ca2809" />

<img width="1213" height="661" alt="image" src="https://github.com/user-attachments/assets/8ddc6600-ca28-47ed-a13e-99657fa92932" />

***
## shadowing.html
This file reflected my wiki entry for [Shadowing Sessions](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Shadowing-Sessions). The unique prefix that I used to convert my GitHub text to HTML text was headers with ```<h1>```.

<img width="1570" height="887" alt="image" src="https://github.com/user-attachments/assets/01b35427-5f81-4787-aab8-149ef9b94964" />

<img width="1583" height="842" alt="image" src="https://github.com/user-attachments/assets/9a6f6028-01fb-40f6-b5fc-d96f4f620e98" />

***
## tickets.html
This file reflected my wiki entry for [Answering Tickets](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Answering-Tickets). The unique prefixes that I used to convert my GitHub text to HTML text were headers with ```<h1>```, paragraphs with ```<p>```, bold text with ```<b>```, and highlighting text with ```<span>``` and ```<span style>```.

<img width="1254" height="660" alt="image" src="https://github.com/user-attachments/assets/ff87fdd1-0a58-467f-ab55-90f0a3f8c67b" />

<img width="1264" height="354" alt="image" src="https://github.com/user-attachments/assets/25888cdf-0c62-44ea-9d98-deb8bf51a39d" />

***
## troubleshooting.html
This file reflected my wiki entry for [Troubleshooting](https://github.com/AidanP017/Aidan-IT-Admin/wiki/Troubleshooting). The only unique prefix that I used to convert my GitHub text to HTML text were headers with ```<h1>```.

<img width="1255" height="354" alt="image" src="https://github.com/user-attachments/assets/302c7591-115d-4ebd-bba9-e7dc840421a0" />

<img width="1264" height="250" alt="image" src="https://github.com/user-attachments/assets/f34ae370-1b08-41d5-b399-42e5384462a2" />

***
# Helpful Resources
1. https://www.w3schools.com/html/html_tables.asp
2. https://www.w3schools.com/html/html_table_borders.asp
3. https://www.w3schools.com/html/html_table_padding_spacing.asp