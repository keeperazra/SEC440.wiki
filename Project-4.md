# Reflections
Late start again. Decided to put the new u(1,2,3) boxes inside the LAN at .11, .12, and .13 respectively. I'm thinking of using a virtual IP of .10, if it turns out that I need one. I think there is another way to handle it, but it's good to have a backup. Next, the general process of setting these up is normal, but a bit tedious. Thankfully, I've got this down at this point. Once they are up, and the proper settings have been modified, I can copy over my SSH key from xubuntu-lan and get to work with ansible.

I decided to stick with a wiki install, although, I decided to go with WackoWiki instead of MediaWiki. I was considering something like osTicket, but I decided it looked a little too complicated to setup in the time I have available. The immediate step for this is to do some work with ansible and get started on the install. Fun fact, apparently `ansible.builtin.command` is not equivalent to `command`. Another fun fact: install php.

The next step is database configuration. Since WackoWiki doesn't support a database cluster on the backend, it looks like I'll be using that virtual IP, and maintaining it using keepalived. I don't exactly like how this option doesn't provide me with the ability to perform load balancing, but it will have to do. I've decided to go with MariaDB Galera as the cluster, given how this option provides me with the best case scenario for being able to arbitrarily have DB hosts going offline and online. I won't have to worry about promoting the master each time it changes.

Attempting to work with Galera has only brought me to `Command did not run: wsrep_sst_rsync ... failed: -255 (Unknown error 255)`. I have not figured out the cause to this, and currently mariadb-server has effectively locked up all three db servers. I'm extremely frustrated.

Solution: `wsrep_node_address` must be defined. (I love that the documentation doesn't even acknowledge this). If it is missing, you will see errors like: `rsync: failed to connect to 127.0.0.1`. This is because the default for this value (which tells the donor how to connect to the joiner) is a value grabbed from the first interface it sees. In this case, it is grabbing the loopback localhost address!

With that last stumbling block out of the way, the major db configuration is finally out of the way. Including the virtual IP address through keepalived again. All that's left to do is create a new mysql user, and complete the WackoWiki install.

Fun discovery, turns out apache proxies require a trailing slash ("/") after the balancer, otherwise it will fail to load certain pages.

## Conclusion
This overall wasn't a horribly complicate project to complete, except for a bit of fiddling with Galera. I'm still not happy that a config option that is actually important to the functioning of the service isn't mentioned at all in the install manual. Ah well, whatever. Other than that, if I had more time to spend on this, I would probably try and figure out a way to better adjust the apache proxy settings so that there isn't an issue with needing to redo actions multiple times before they take (when both web servers are online). I'm still not 100% sure as to the cause, but I believe the symptoms could be mitigated quite easily by changing the lbmethod (load balance method) to something different.

Other important details:
* WackoWiki was installed from https://github.com/WackoWiki/wackowiki/tree/6.0.18
* A snapshot of all config files can be found [here](https://github.com/keeperazra/SEC440/tree/35f10e5ab9438f39553e9630120ef00a8fdbc1de/config). See specifically db[1,2,3] and web0[1,2]. Both ha proxies also needed a minor update due to an issue in the `ProxyPass` directive.
* For how they got that way, see [here](https://github.com/keeperazra/SEC440/tree/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible). All configuration, outside of testing and the generation of config.php, was done through Ansible.
    1. Ran [db_updater.yaml](https://github.com/keeperazra/SEC440/blob/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible/db_updater.yaml) against [db](https://github.com/keeperazra/SEC440/blob/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible/db) to generate a redundant MariaDB instance.
    2. Create user `web` in MySQL, and create the `wacko` database.
    3. Generate and templatize [config.php](https://github.com/keeperazra/SEC440/blob/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible/templates/web/config.php.j2).
    4. Run [web_updater.yaml](https://github.com/keeperazra/SEC440/blob/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible/web_updater.yaml) against [web](https://github.com/keeperazra/SEC440/blob/35f10e5ab9438f39553e9630120ef00a8fdbc1de/ansible/web).

# Test plan
* Through xubuntu-wan, access web. Web application should display. Different logos will reflect the different servers. Refresh to display.
    * Stop httpd on one of the servers, refresh to demonstrate web is still redundant.
* Create a page.
    * In each database server run `SELECT title, modified FROM wacko_page;`
* File recovery.
    * Ideally would use a virtual file system such as Gluster or LizardFS.
    * Could also just jury-rig something with rsync, but this could cause collisions.
