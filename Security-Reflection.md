# Problem 1
SSH requirements were lessened to accommodate Ansible.

## Solution
A dedicated deployer account should be created that would have lesser login requirements, but would be more stringently monitored and have somewhat less access. Ideally perhaps it wouldn't have actual shell access, but I don't know if that would conflict with Ansible. Additionally, encrypted secrets can be stored in Ansible, allowing a password to be saved in a secure manner. Alternately, I believe it is possible to require Ansible to prompt for the password (or whatever other authentication factor) as needed, but this may not be very efficient, especially if you have to put in a password for every device.

# Problem 2
Despite there being zones setup in the network, there are no actual firewalls restricting network traffic between these zones.

## Solution
Setting up firewall rules without first having a centralized logging infrastructure (which is a problem itself) is bound to result in some infuriating debugging moments. I personally would prefer to have centralized logging setup so that I can monitor the firewall drops without needing to venture into each specific firewall to see where the problem may be. However, given that this network is using only two redundant firewall devices, it shouldn't be that big of a problem without them. Therefore, one should analyze the traffic going in and out of each zone, and restrict based on the observed normal traffic.

# Problem 3
Both VYOS firewalls accept SSH connections from any interface.

## Solution
Ideally, the network would probably have a dedicated MGMT subnet, and this is where most of the management actions should come from. In this case, it would probably be best to only allow SSH from the LAN zone (and perhaps only allow certain IPs), though the proper implementation of a MGMT zone would be preferred.

# Problem 4
VRRP seems to be configured so that, at least by default, you just need the group name, vrid, and virtual address, and then you can insert another router into the setup. This seems like an easy way to have a man in the middle type attack happen.

## Solution
I noticed this first when reviewing the keepalived config options, and saw that these included an authentication method. Such a command appears to exist in vyos (`set high-availability vrrp <group> authentication`), however I can't find any real online documenation regarding these options. Still I imagine they could be implemented similarly without much difficulty.