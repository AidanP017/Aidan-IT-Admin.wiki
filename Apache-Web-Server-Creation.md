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