## Configure Samba ##

    $ vim /etc/samba/smb.conf

    [shared]
       path = /home/shared
       writable = yes

    [yoann]
       path = /home/yoann
       writable = yes

    $ sudo smbpasswd -a yoann
    $ sudo service smbd restart

## Configure firewall ##

    $ vim /etc/init.d/firewall.sh

    # Samba                                       
    iptables -A INPUT -p tcp --dport 139 -j ACCEPT
    iptables -A INPUT -p tcp --dport 445 -j ACCEPT

    $ sudo /etc/init.d/firewall.sh restart