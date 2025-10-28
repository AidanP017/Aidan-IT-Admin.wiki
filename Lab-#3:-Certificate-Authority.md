# Purpose
In this lab, I installed Active Directory Certificate Services on my Windows server and configured an Apache server on my Rocky Linux VM to utilize a certificate for accessing the latter server in a browser.
***
# Installing Active Directory Certificate Services
In Server Manager on your Windows Server, install the Certificate Services and Web Enrollment.

* **Manage > Add Roles and Features**
* * Check off **Active Directory Certificate Services** in the **Server Roles** tab
* * Check off **Certification Authority** and **Certification Authority Web Enrollment** in the **Role Services** tab
* * Complete the installation
* Under the flag symbol, complete the post-deployment configuration for Active Directory Certificate Services using the default settings.

In a browser, navigate to **https://your_ip/certsrv** to see the Welcome page for the Certificate Services associated with your domain.

<img width="1590" height="484" alt="image" src="https://github.com/user-attachments/assets/5bc323e4-5b4c-434c-b961-8d4220dd2bb6" />

***
# Installing and Configuring Apache on Rocky Linux
If not installed, install Apache on the Rocky Linux VM: ```sudo dnf install httpd -y```

<img width="1573" height="611" alt="image" src="https://github.com/user-attachments/assets/a36a1d2b-a412-4d4e-aa46-31a2655c8289" />

Ports 80 and 443 will also need to be opened since they are blocked by default.

```
sudo firewall-cmd --add-port 80/tcp
sudo firewall-cmd --add-port 443/tcp
```

Lastly, install **mod_ssl** since Apache is being used: ```sudo dnf install mod_ssl -y```

In a browser, navigate to your Rocky Linux IP to verify that you can access the Apache server test page.

<img width="1559" height="878" alt="image" src="https://github.com/user-attachments/assets/450aac25-0d7f-4fc7-b666-076008d86950" />

***
# Creating an OpenSSL Certificate
While still SSH'd into Rocky Linux, install and create an OpenSSL certificate.

```
sudo dnf install openssl -y
cd /etc/ssl/certs
sudo openssl req -new -newkey rsa:2048 -nodes -keyout key.key -out certificate_request_name.csr
```

<img width="1567" height="695" alt="image" src="https://github.com/user-attachments/assets/155fe7e8-8035-4c8c-97f4-4e88b35c539f" />

***
# Requesting a Certificate on Windows
On Windows, request a certificate from the webpage and submit an advanced certificate request. Copy and paste the contents of your .csr file into the box and specify **Web Server** as the certificate template. Submit the request and download the certificate as **Base 64 encoded**.

<img width="792" height="444" alt="image" src="https://github.com/user-attachments/assets/5709f53d-daac-42c6-a46c-963c2c4b9c2b" />

<img width="2508" height="1060" alt="image" src="https://github.com/user-attachments/assets/65fea8c2-a564-4208-a993-909f1d9bfcc0" />
