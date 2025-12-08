### sudo dnf install iptables-services
### sudo systemctl enable iptables
### sudo systemctl start iptables
### sudo iptables -I INPUT -s 172.16.238.14 -p tcp --dport 5004 -j ACCEPT
### sudo iptables -I INPUT 2 -p tcp --dport 5004 -j DROP
### sudo service iptables save