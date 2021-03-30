# Cleanup
Cutting down on the VMs in the environment, most are not needed at the moment, and we are not sticking around with redundancy.

## Delete
* ha1
* ha2
* u1
* u2
* u3
* vyos2
* web02

## Keep (and reconfigure)
* vyos1
* web01 (uninstall web application)
* xubuntu-lan
* xubuntu-wan (probably doesn't need reconfiguring)

## Keep?
* mgmt - I've never powered this on, so I'm not sure what to do about it. It can stay for now

## Records
I've decided to rework my repository a bit. Change how ansible is laid out a little so that it isn't so messy. I'm thinking of a tree like:
```
Ansible
|-- inventory.txt
|-- [Group]
    |-- inventory.txt
    |-- playbook.yml
    |-- templates
        |-- template.j2
```
This also makes a fair bit of sense, since many of these VMs are going away.

Vyos is, again, one of those things that just doesn't like automation. But then again, setting interface addresses though an automated process that connects over the network was always bound to cause problems.