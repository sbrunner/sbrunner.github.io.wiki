== Réseau (network) ==
;Limiter la bande passante
 trickle -d 10 wget http://linuxfr.org/

;Nom à partir de l'adresse IP
 host 192.168.1.1
;Adresse IP à partir d'un nom
 host sun4

;Mac adresse
 ping -c 2 server
 arp -a

;Acrive connexions
 netstat --protocol=inet -p
ou
 lsof -i

;Lister les services lancés et les ports qu'ils utilisent
 nmap -p 1-10000 localhost

;process tcp en mode listenning
 netstat -tlnp
;process udp en mode listenning
 netstat -ulnp
;process en mode listenning
 netstat -lnp
;tous les process ouverts
 netstat -anp

;Dump
 tcpdump 

;Ana­ly­ser est un ser­veur avec wireshark
sur le serveur
 sudo tcpdump -i eth0 -x -s0 -w /tmp/dump0.dump
sur un client quelconque avec wireshark
 scp serveur:/tmp/dump0.dump .
''puis cliquer sur open dans wireshark pour lire la capture ainsi obtenue''

;OR
 sudo dumpcap -i eth0 -w a_file
 wireshark -r file

=== IPTables store ===
edit file /etc/network/option and activate forward

 ip_forward=yes

uncompress iptables
 gunzip /usr/share/doc/iptables/examples/oldinitdscript.gz -c > /etc/init.d/iptables
 chmod +x /etc/init.d/iptables
 mkdir /var/lib/iptables
 chmod 700 /var/lib/iptables

with sysv-rc-conf activate level 2, 3, 4, 5, 6, S

 /etc/init.d/iptables save active
 /etc/init.d/iptables load inactive
 /etc/init.d/iptables load active

=== DNS ===

 [[wikipedia:fr:nslookup|nslookup]] name_to_test.com

 [[wikipedia:fr:Dig (programme informatique)|dig]] name_to_test.com

 [[wikipedia:fr:Dig (programme informatique)|dig]] +short -x {ip}

 host {checkIp or hostname} [dns server]

=== Network manager ===
; Restart :
 sudo "/etc/dbus-1/event.d/25NetworkManager restart"
 sudo "/etc/dbus-1/event.d/26NetworkManagerDispatcher restart"

===NFS===
http://www.bxlug.be/articles/200

 showmount -e 192.168.1.40

 192.168.1.40:/home/Share /mnt/iomega_NAS_100 nfs user,rsize=8192,wsize=8192,timeo=14,intr,noauto 0 0

nosuid ?

Voir aussi :
* http://koivi.com/nas-nfs-netatalk/
* http://www.delafond.org/traducmanfr/man/man8/showmount.8.html

===Désactive IPV6===

Editer le fichier :
 /etc/modprobe.d/aliases
Rechercher la ligne :
 alias net-pf-10 ipv6
Remplace par :
 alias net-pf-10 off
Sauve reboot.

Source : http://ubuntuforums.org/showthread.php?t=6841

===Securité===
 sudo apt-get install sshguard denyhosts chkrootkit

===Hoax===
* [[Canular]]
* http://www.hoaxbuster.com/

===Monitoring===
Zabbix 
* http://www.zabbix.com/forum/showthread.php?t=51
* http://sourceforge.net/projects/zabbix/

* http://packages.debian.org/rrdtool
* http://perfparse.sourceforge.net/

Oreon
* http://packages.debian.org/testing/x11/wmnetmon

===Proxy===
* http://christian.caleca.free.fr/squid/fonctionnement.htm
==== Transparent ====
 sudo iptables -t nat -A OUTPUT -p tcp --dport 80 -m owner --uid-owner proxy -j ACCEPT
 sudo iptables -t nat -A OUTPUT -p tcp --dport 3128 -m owner --uid-owner proxy -j ACCEPT
 sudo iptables -t nat -A OUTPUT -p tcp --dport 80 -j REDIRECT --to-port 8080

=== Squidguard ===

http://cri.univ-tlse1.fr/documentations/cache/squidguard.html

 sudo -s
 zcat /usr/share/doc/squidguard/examples/squidGuard.cgi.gz | iconv -f iso8859-1 -t utf8 > /usr/lib/cgi-bin/squidGuard.cgi

===FTP===

; ProFTP
* http://www.proftpd.org/docs/directives/linked/config_ref_Anonymous.html
* http://www.coagul.org/article.php3?id_article=184

; Clients
* mirror
* ftp-uploader
* tnftp
* lftp
* wget
* wput

=== Postfix ===
Dans le main.cf renseignes le smtp de ton provider (relayhost=), le hostname et le mydomain.

http://forum.ubuntu-fr.org/viewtopic.php?pid=1599603#p1599603

===NIS===

 sudo apt-get install nis

domain name: msr

on file /etc/yp.conf add:

 ypserver 192.168.1.2

on file /etc/passwd add:

 +::0:0:::

on file /etc/shadow add:

 +::::::::

on file /etc/group add:

 +:::

add the public IP (128.178.70.177) to the fileserver file /etc/ypserve.securenet.

===NTP===

 sudo apt-get install ntpdate ntp-server

Edit file /etc/default/ntpdate :change NTPSERVERS to cognac.epfl.ch ⇒

 NTPSERVERS="cognac.epfl.ch"
 #NTPSERVERS="pool.ntp.org"
 #
 # additional options for ntpdate
 #NTPOPTIONS="-v"
 NTPOPTIONS="-u"

sudo apt-get install libpam-ldap libnss-ldap portmap openssh-server sendmail nfs-common

=== LDAP & PAM & NSS ===

Edit files for LDAP (128.178.70.40 / lthcserv1.epfl.ch - dc=lost - bind_policy soft)

 /etc/libnss-ldap.conf
 /etc/nss-ldap.conf
 /etc/pam_ldap.conf

Edit files for pam & nss see http://doc.ubuntu-fr.org/applications/ldap_client

 /etc/nsswitch.conf
 /etc/pam.d/common-account
 /etc/pam.d/common-auth
 /etc/pam.d/common-password
 /etc/pam.d/common-session

Test
 getent passwd ''some_ldap_user''
 getent group ''some_ldap_group''

===sendmail===

(/etc/main/sendmail.cf) the line start with D replace by**

 Dlthmail.epfl.ch

===Cups===

Edit files for cups activate browsing

 /etc/cups/cupsd.conf

add

 Browsing On
<nowiki>Entrez le texte non formaté ici</nowiki>
