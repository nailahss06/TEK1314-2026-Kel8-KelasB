cisco@SRV-SASSY-KEL08:~$ ping 192.168.8.100
PING 192.168.8.100 (192.168.8.100) 56(84) bytes of data.
64 bytes from 192.168.8.100: icmp_seq=1 ttl=64 time=0.927 ms
64 bytes from 192.168.8.100: icmp_seq=2 ttl=64 time=0.570 ms
^C
--- 192.168.8.100 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1011ms
rtt min/avg/max/mdev = 0.570/0.748/0.927/0.178 ms
cisco@SRV-SASSY-KEL08:~$ ping 192.168.8.50
PING 192.168.8.50 (192.168.8.50) 56(84) bytes of data.
64 bytes from 192.168.8.50: icmp_seq=1 ttl=64 time=1.03 ms
64 bytes from 192.168.8.50: icmp_seq=2 ttl=64 time=0.557 ms
^C
--- 192.168.8.50 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.557/0.794/1.031/0.237 ms
cisco@SRV-SASSY-KEL08:~$ sudo ss -tlnp
[sudo] password for cisco: 
State     Recv-Q    Send-Q       Local Address:Port        Peer Address:Port    Process                                                                         
LISTEN    0         128                0.0.0.0:2222             0.0.0.0:*        users:(("sshd",pid=1689,fd=3))                                                 
LISTEN    0         32                 0.0.0.0:21               0.0.0.0:*        users:(("vsftpd",pid=850,fd=3))                                                
LISTEN    0         4096         127.0.0.53%lo:53               0.0.0.0:*        users:(("systemd-resolve",pid=530,fd=14))                                      
LISTEN    0         151              127.0.0.1:3306             0.0.0.0:*        users:(("mysqld",pid=930,fd=33))                                               
LISTEN    0         5                  0.0.0.0:631              0.0.0.0:*        users:(("socat",pid=1925,fd=6))                                                
LISTEN    0         70               127.0.0.1:33060            0.0.0.0:*        users:(("mysqld",pid=930,fd=21))                                               
LISTEN    0         100                0.0.0.0:1883             0.0.0.0:*        users:(("mosquitto",pid=856,fd=5))                                             
LISTEN    0         128                   [::]:2222                [::]:*        users:(("sshd",pid=1689,fd=4))                                                 
LISTEN    0         64                       *:23                     *:*        users:(("xinetd",pid=1709,fd=5))                                               
cisco@SRV-SASSY-KEL08:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
2222/tcp                   ALLOW IN    Anywhere                   # SSH
1883/tcp                   ALLOW IN    Anywhere                  
3306/tcp                   ALLOW IN    Anywhere                   # MySQL
2222/tcp (v6)              ALLOW IN    Anywhere (v6)              # SSH
1883/tcp (v6)              ALLOW IN    Anywhere (v6)             
3306/tcp (v6)              ALLOW IN    Anywhere (v6)              # MySQL

cisco@SRV-SASSY-KEL08:~$ sudo mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.46-0ubuntu0.22.04.4 (Ubuntu)

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)

mysql> SELECT user, host FROM mysql.user;
+------------------+-----------+
| user             | host      |
+------------------+-----------+
| debian-sys-maint | localhost |
| mysql.infoschema | localhost |
| mysql.session    | localhost |
| mysql.sys        | localhost |
| root             | localhost |
| sassy_app        | localhost |
+------------------+-----------+
6 rows in set (0.00 sec)

mysql> exit
Bye
cisco@SRV-SASSY-KEL08:~$