# Reflections
This project will be a little different from before. Unlike prior projects, it will involve a public facing endpoint, so more care will be taken to ensure that no secure configuration is leaked. This portion of the environment however, will be dismantled rather soon.

Setup this time includes a set of AWS EC2 nodes. The first is an Ubuntu 20.04 running as my Jumpbox. The second is a RedHat Enterprise Linux server with no public IP address, and only accepting connections from the security group of the first box.

The process was relatively simple, following the instructions on https://github.com/thedunston/nowire. There was a bit of a problem with the install script, being that it defaults to a headless install, even if the user doesn't want to do so. This has been resolved upstream. Additionally the configuration option for peer IPs states that 0 acts as an unlimited option. This is not the case, and is another issue I will be raising upstream at a later point. Additionally, the AWS instances do not, by default, allow password-based authentication. This is a fairly simple sshd_config change.

For setting up a secret server only accessible through the proxy, I decided to just install httpd on my RHEL box. This was... more complicated than it needed to be. Since this box doesn't have internet access, I need to setup an additional proxy so that I can get out of the RHEL box to install anything onto it. I just pulled down squid onto the Ubuntu node, opened it up to everything (since I couldn't get the acl rules working in a short period of time). Downloading was easy, and I just created a basic webpage on RHEL.

Regarding client installs, there is a bit of funky business at play in places. The powershell install doesn't support self-signed certificates natively, but can be updated (see [my version of the file](https://github.com/keeperazra/SEC440/blob/fb3cd33862746adff498837136b2f25eb957d9f6/config/win10-nowire/WindowsNowireVPN.ps1#L35-L47)). For a linux install, it was pretty seamless, except that I had turned off my apache2 webserver last night. But that was an easy fix.

## Conclusion
Overall this wasn't a terribly difficult project to put together. I have several suggestions for Duane's NoWire project, which I will raise in his repository. I quite look forward to using this in the future, and seeing where this all goes.

# Test plan
Demonstrate VPN connection on xubuntu-lan. SSH into 10.8.0.1 (the Jump box), as well as 172.31.89.48 (curl it too!). Then start the proxy on Windows, and demonstrate the webpage in a browser. Ping 10.0.8.1 and 10.0.8.4 (xubuntu-lan).

# Configuration
In this case, all of the configuration is snapshotted [here](https://github.com/keeperazra/SEC440/tree/fb3cd33862746adff498837136b2f25eb957d9f6/config). However, only the following directories have any relevance to this project:
* [jump1](https://github.com/keeperazra/SEC440/tree/fb3cd33862746adff498837136b2f25eb957d9f6/config/jump1)
* [secretsrv](https://github.com/keeperazra/SEC440/tree/fb3cd33862746adff498837136b2f25eb957d9f6/config/secretsrv)
* [win10-nowire](https://github.com/keeperazra/SEC440/tree/fb3cd33862746adff498837136b2f25eb957d9f6/config/win10-nowire)
* [xubuntu-lan](https://github.com/keeperazra/SEC440/tree/fb3cd33862746adff498837136b2f25eb957d9f6/config/xubuntu-lan)