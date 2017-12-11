when uploading zip file greater than 3MB fail and upload button disable and out of memory error in sakai.
So,change max_allowed_packet size of sakaidatabase.
#change max_allowed_packet size

```[root@localhost sakai]#mysql -u root -p`

enter password:###

`mysql>use sakaidatabase;`

`mysql>select @@global.max_allowed_packet;`

```+-----------------------------+
| @@global.max_allowed_packet |
+-----------------------------+
|                      4194304|
+-----------------------------+
1 row in set (0.00 sec)```


`mysql> SET GLOBAL max_allowed_packet=1073741824;`

`mysql> Select @@global.max_allowed_packet;`

+-----------------------------+

| @@global.max_allowed_packet |

+-----------------------------+

|                  1073741824 |

+-----------------------------+

`mysql> show variables like 'max_allowed_packet%' ;`

