# Setup
I'm doing this in an Ubuntu 20.04 environment, just because it's easier to work with.

```
sudo apt install python3-pip python3-venv
cd /home/alex/SEC440/oauth/
python3 -m venv venv
source venv/bin/activate
pip3 install requests-oauthlib flask PyOpenSSL
python3 oauth_flask.py
```
I opted for the simpler setup of having oauth_config.py be a file that contains the client_id and client_secret variables. See oauth_sample.py for an example of what this file looks like (it's really simple).