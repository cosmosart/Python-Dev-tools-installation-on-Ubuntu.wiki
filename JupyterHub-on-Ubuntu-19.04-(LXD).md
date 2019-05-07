1. Install pip 

`apt install python3-pip`

2. Install npm

`apt install npm`

3. Check npm version

`npm -v`

if npm version less than 6.3 need to upgrade for Node.js v10.x.x

`npm install -g npm@latest`

4. Install Jupyterhub

`pip install jupyterhub`

5. install configurable-http-proxy

`npm install -g configurable-http-proxy`

6. install notebook

`pip install notebook`

7. Generate jupyterhub config file

`jupyterhub --generate-config`

8. Config JupyterHub

`nano jupyterhub_config.py`

`c.JupyterHub.admin_access = False`

`c.JupyterHub.admin_users = {_USERNANE_}`

`c.JupyterHub.authenticator_class = 'jupyterhub.auth.PAMAuthenticator'`

`# c.JupyterHub.port = port`

`c.Authenticator.whitelist = {_USERNANE_}`
