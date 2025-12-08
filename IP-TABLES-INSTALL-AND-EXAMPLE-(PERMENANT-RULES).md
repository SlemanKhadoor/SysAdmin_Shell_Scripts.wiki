### sudo dnf install iptables-services
### sudo systemctl enable iptables
### sudo systemctl start iptables
### sudo iptables -I INPUT -s **X.X.X.X** -p tcp --dport **X** -j ACCEPT
### sudo iptables -I INPUT 2 -p tcp --dport **X** -j DROP
### sudo service iptables save