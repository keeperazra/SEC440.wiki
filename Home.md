Welcome to the SEC440 wiki!

This page lists global config as it is currently. For status as of a specific point in time, check each project page.

* [[Project 1]]
* [[Project 2]]

# Network Map
![Network Map](https://raw.githubusercontent.com/keeperazra/SEC440/master/images/Network%20Map.png)

# vyos0[12]
* vyos01 specific:
    * WAN IP: 10.0.17.11
    * LAN IP: 10.0.5.2
* vyos02 specific:
    * WAN IP: 10.0.17.51
    * LAN IP: 10.0.5.3
* WAN VRRP:
    * vrid: 151
    * group: wangroup1
* LAN VRRP:
    * vrid: 51
    * group langroup1
* Interface eth0: WAN
* Interface eth1: LAN

NAT:
```
destination {
    rule 10 {
        description "access to web01 from WAN"
        destination {
            port 22,80
        }
        inbound-interface eth0
        translation {
            address 10.0.5.100
        }
    }
}
source {
    rule 10 {
        outbound-interface eth0
        source {
            address 10.0.5.0/24
        }
        translation {
            address masquerade
        }
    }
}
```

high-availability:
```
vrrp {
    group langroup1 {
        interface eth1
        virtual-address 10.0.5.1/24
        vrid 51
    }
    group wangroup1 {
        interface eth0
        virtual-address 10.0.17.71/24
        vrid 151
    }
}
```

other:
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
delete system console
```

# xubuntu-wan
* IP: 10.0.17.31/24
* Gateway: 10.0.17.2

# xubuntu-lan
* IP: 10.0.5.6/24
* Gateway: 10.0.5.1

# web01
* IP: 10.0.5.100/24
* Gateway: 10.0.5.1
* Packages: `httpd https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm google-authenticator`

## MFA on SSH
Requires package `google-authenticator`, and must run tool with same name to generate config.

Modification to `/etc/pam.d/sshd`:
```
auth required pam_google_authenticator.so nullok
```
Modification to `/etc/ssh/sshd_config`:
```
ChallengeResponseAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```