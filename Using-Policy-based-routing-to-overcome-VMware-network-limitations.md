
```
nmcli connection modify ens192 ipv4.routes "0.0.0.0/0 192.168.250.254"
nmcli connection modify ens192 +ipv4.routes "0.0.0.0/0 192.168.250.254 table=200"
nmcli connection modify ens224 ipv4.routing-rules "priority 201 from 192.168.201.0/24 iif ens224 lookup 200"
nmcli connection modify ens256 ipv4.routing-rules "priority 202 from 192.168.202.0/24 iif ens256 lookup 200"
```

Routes assigned to interfaces:
```
[root@localhost /]# nmcli connection show ens192 | grep ipv4.routes
ipv4.routes:                            { ip = 0.0.0.0/0, nh = 192.168.250.254 }; { ip = 0.0.0.0/0, nh = 192.168.250.254 table=200 }
[root@localhost /]# nmcli connection show ens256 | grep ipv4.routes
ipv4.routes:                            --
[root@localhost /]# nmcli connection show ens224 | grep ipv4.routes
ipv4.routes:            
```

The `To_Outside_via_FortiGate` route table:
```
[root@localhost /]# ip route show table 200
default via 192.168.250.254 dev ens192 proto static metric 100
192.168.250.254 dev ens192 proto static scope link metric 100

```

Routing rules assigned to interfaces:
```
[root@localhost /]# nmcli connection show ens192 | grep ipv4.routing-rules
ipv4.routing-rules:   
[root@localhost /]# nmcli connection show ens224 | grep ipv4.routing-rules
ipv4.routing-rules:                     priority 201 from 192.168.201.0/24 iif ens224 table 200
[root@localhost /]# nmcli connection show ens256 | grep ipv4.routing-rules
ipv4.routing-rules:                     priority 202 from 192.168.202.0/24 iif ens256 table 200

[root@localhost /]# ip rule list
0:      from all lookup local
201:    from 192.168.201.0/24 iif ens224 lookup To_Outside_via_FortiGate
202:    from 192.168.202.0/24 iif ens256 lookup To_Outside_via_FortiGate
32766:  from all lookup main
32767:  from all lookup default
```