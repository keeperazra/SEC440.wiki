## Reflections
I entered the project with the intention of getting everything automated from the start. After a bit of reflection on what that would actually entail, I decided I would be able to get everything up and running faster if I did it manually. Automation is still on the table, as I plan on migrating the config to Ansible, though I was also considering looking into salt. I also considered puppet and chef, but those are a bit too heavy duty for the network we're working with right now, and they require a controller server, which currently isn't on the table.

My first step was to create the [network map](https://github.com/keeperazra/SEC440/blob/master/images/Network%20Map.png), and then to configure both vyos routers. For configuration steps, I still rely on [this](https://github.com/keeperazra/tech/wiki/SEC350), though I do plan on streamlining it at some point. General process is:
1. Configure interfaces
2. Configure default gateway (static routes)
3. Configure DNS and DNS listener
4. Configure PAT (nat source rules)
5. Configure NAT as needed (nat destination rules)

Doing this manually does get a bit tedious, but there isn't too much so it is manageable. Creating a tool would be helpful, but all of this is needed anyway for any device inside the network to be able to reach the internet, where the tool is located. I'll need to do some planning in the future. I may setup a system for doing this from the WAN, but my priority for now is migrating to automation.

Next, installed requisite packages on web01 (httpd and google-authenticator), as well as vim. Also installed curl on xubuntu-\*, since that is needed. Configured network on web01, had a hiccup because I forgot to specify the subnet prefix, but this was resolved without issue. Setup sshkeys from xubuntu-\* to web01, at first for convenience, but then because I realized that I now had three-factor authentication.

Setup of MFA was rather simple, run google-authenticator, and then edit /etc/pam.d/sshd and /etc/ssh/sshd_config so they know how to use it. I was considering disabling password authentication altogether (this way it would be ssh key and TOTP token only), but I decided more security factors is better.

For the next project, I intend to keep a running "log" of what I'm doing to better track what I do. Creating most of this at the end means that details will become fuzzy and I may have missed several details.

To do for later: migrate config snapshots to actual config files, will reduce the effort needed to create, but will also require config through git.

## Test plan
On xubuntu-wan:
* [ ] `curl http://10.0.17.11` - vyos01 - Requirement 3.1
* [ ] `curl http://10.0.17.51` - vyos02
* [ ] `curl http://10.0.17.71` - Virtual address
* [ ] `arp -a` - Requirement 1
* [ ] `ssh alex@10.0.17.71` - Requirement 3.2

On xubuntu-lan:
* [ ] `tracepath 10.0.17.2` - Requirement 2

VSphere:
* [ ] Disconnect network interfaces on active firewall

On xubuntu-lan:
* [ ] `tracepath -m 3 champlain.edu` - Requirement 4

## Requirements
1. From WAN, determine real firewall host behind virtual IP using arp.
2. From xubuntu-lan, determine real firewall host using `tracepath 10.0.17.2`
3. Port forwarding from WAN to virtual IP:
    1. http
    2. SSH with MFA
4. After disabling the active firewall, xubuntu-lan should still have access to the internet, and tracepath should reflect the redundant firewall.

## Configuration snapshot
### vyos0[12]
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

### xubuntu-wan
* IP: 10.0.17.31/24
* Gateway: 10.0.17.2

### xubuntu-lan
* IP: 10.0.5.6/24
* Gateway: 10.0.5.1

### web01
* IP: 10.0.5.100/24
* Gateway: 10.0.5.1
* Packages: `httpd https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm google-authenticator`

#### MFA on SSH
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