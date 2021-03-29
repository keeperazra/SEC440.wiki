# Reflections
This project will be a little different from before. Unlike prior projects, it will involve a public facing endpoint, so more care will be taken to ensure that no secure configuration is leaked. This portion of the environment however, will be dismantled rather soon.

Setup this time includes a set of AWS EC2 nodes. The first is an Ubuntu 20.04 running as my Jumpbox. The second is a RedHat Enterprise Linux server with no public IP address, and only accepting connections from the security group of the first box.

The process was relatively simple, following the instructions on https://github.com/thedunston/nowire. There was a bit of a problem with the install script, being that it defaults to a headless install, even if the user doesn't want to do so. This has been resolved upstream. Additionally the configuration option for peer IPs states that 0 acts as an unlimited option. This is not the case, and is another issue I will be raising upstream at a later point. Additionally, the AWS instances do not, by default, allow password-based authentication. This is a fairly simple sshd_config change.

## Conclusion

# Test plan