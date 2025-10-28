# Purpose
In this lab, I installed and configured forward and reverse lookup zones in the DNS Manager on my Windows server. Verification of success was determined by the output of the ```nslookup``` command, which should return the hostname and IP address of every VM.
***
# 

```
sudo nmcli connection modify ens18 ipv4.ignore-auto-dns yes
sudo nmcli connection modify ens18 ipv6.ignore-auto-dns yes
```
Add **search apasek.local** to /etc/resolv.conf
