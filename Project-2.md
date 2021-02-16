# Reflections
Starting this week out really late (3:00pm Monday!). Also doing some modifications. I've updated my Cyber.Local VPN so that it uses split tunneling, and then connected to vcenter01 through VMware instead of my browser. This was mostly just to see if I could, but also simplifies my ability to connect to the VMs. Additionally, I do now have a way to move files from my computer to the VM without needing to authenticate to any service, which is an interesting trick I used to setup git access.

I created my key and configured it for github on the local machine, and then put it in an ISO file I could connect to the VMs, allowing me to then just pull the requisite files and then run with it. This setup is a bit risky, as it does require transferring a private key around, but I have taken steps to reduce any impact.

Next change, to grab and manage config from a central location (in this case xubuntu-lan as it is the best option at the moment), I modified port forwarding on vyos to only apply to the virtual address, and that a direct connection to the vyos device will not be forwarded. Then, grabbed relevant config files and put them on git.

Now, let's install ansible, because I don't feel like duplicating so much stuff anymore. Looks like a simple `apt install ansible` on x-ubuntu, so I'm now going to setup a set of ansible playbooks for the different sets of machines to apply config changes to them.

I first created an ansible playbook for deploying updates for web servers, requiring that I disable ssh MFA. ~~And the next step was to do this for the ha devices, with the added complexity that, other than network configuration, this would be done from scratch.~~ Actually, I decided to move into adding the OPT network to my environment, configuring the vyos devices, and adding support to ansible their configuration. I copied the config of one of the devices, and then configured it into a template that I could load. I then installed the vyos.vyos ansible extension so that I can manage vyos properly and not hack things. Then, simply set it to apply the changes. This needs to install python3-paramiko in order to work properly. Along with a lot of testing. Turns out it's probably not a good idea to directly turn config.boot into a template, as this wound up setting the wrong things, and deleting config that wasn't listed.

With the OPT network online, the next step is actually the proxy setup. I decided to go with an apache2 reverse proxy, but it does have the downside that there isn't a clear option for round-robin. Additionally, you do need to enable a lot of apache2 mods, but once you find out which, it gets a lot easier from there. What's not easy is the fact that ha1 and ha2 can't seem to reach web02, even if they can reach web01. There are no firewalls in play, so I'm not sure what the problem is at the moment.

Oh, it's this again. I forgot to set the subnet prefix again. Reminder: if your packets can't go out of part of the network, but can access the internet, then check your prefix. It defaults to 8, which means that the entire private address space of 10.0.0.0 is considered on the device's LAN, which means that it doesn't send anything in that network to the gateway.

And, I almost forgot to update the port forwarding from WAN to point to the proxy virtual IP.

## Conclusion
Netplan wasn't a problem. I've dealt with it before, and all I really need is my reference file, `netplan try`, and absolutely no second tries. The real odd problem was those CentOS7 boxes. I restarted web01 to test something, and after the restart, it kept losing the ens190 network interface. I had no idea what was going on, and the logs were not helpful either. I managed to pull up nmtui while the network was present (after another restart) and it kept after that.

Using Apache2 for load balancing does seem rather more tedious than alternatives. ([See also](https://github.com/keeperazra/SEC440/blob/7a5876006b96c064975da5eb3dacf961ff647e25/ansible/ha_updater.yaml#L31-L60)). But, at the same time, it is something I was familiar with, and I didn't just want to wind up doing the same thing from the instructions video. I suspect part of that also had to do with how I configured it, but it works.

Ansible was a pretty good idea, even if it did eat up some time for testing, and causing problems by directly coping all settings for vyos1 onto vyos2, but it all worked out in the end. Having the infrastructure in place will also make it easier to work with moving forward.

# Test plan
* On xubuntu-wan, curl your vyos virtual IP address. This should take you to the active web server via a fully redundant link.
    * Curl multiple times to demonstrate load balancing.
* Bring down the active router
* Repeat the curl test
* Bring down the active web server
* Repeat the curl test
* Bring down the active proxy server
* Repeat the curl test

# Configuration
All major config files can be viewed [here](https://github.com/keeperazra/SEC440/tree/7a5876006b96c064975da5eb3dacf961ff647e25/config), in the state that they were at the end of the setup.

Created ansible playlists:
* [ha_updater.yaml](https://github.com/keeperazra/SEC440/blob/master/ansible/ha_updater.yaml)
* [vyos_updater.yaml](https://github.com/keeperazra/SEC440/blob/master/ansible/vyos_updater.yaml)
* [web_updater.yaml](https://github.com/keeperazra/SEC440/blob/master/ansible/web_updater.yaml)

They must be run using `ansible-playbook -i $group $playbook.yaml` in the ansible directory, replacing `$group` with one of `ha`, `vyos`, or `web`.