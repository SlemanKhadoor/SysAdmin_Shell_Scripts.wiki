sudo dnf install iptables-services
<br>sudo systemctl enable iptables
<br>sudo systemctl start iptables
<br>sudo iptables -I INPUT -s **X.X.X.X** -p tcp --dport **X** -j ACCEPT
<br>sudo iptables -I INPUT 2 -p tcp --dport **X** -j DROP
<br>sudo service iptables save