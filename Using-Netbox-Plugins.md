To utilize plugins that have been created by users within the [NetBox Community](https://github.com/netbox-community/netbox/wiki/Plugins) a custom Docker image must be created. 

## Step 1 - Fresh Install

Lets start with a fresh install of netbox-docker.

1. Clone this repository `git clone -b release https://github.com/netbox-community/netbox-docker.git` to a new folder
2. If required, **change** the `/env/netbox.env` file to your required settings.
3. In the **root of the new folder**, **create** the following files (leave them blank): `plugin_requirements.txt` `Dockerfile-Plugins` `docker-compose.override.yml`

## Step 2 - Modify New Files
### `plugin_requirements.txt`
This file contains a list of the NetBox Plugins (as **PyPi Python Packages**) to be installed during the building of the Docker image. 

For example if you wish to add the `netbox-secrets` plugin:

Add _netbox-secrets_ If you are using Netbox > 3.5:
```
netbox-secrets
```

or add _netbox-secretstore_ If you are using Netbox < 3.5:
```
netbox-secretstore
```

### `Dockerfile-Plugins`
This is the Dockerfile used to build the custom Image. 

Put the following contents into that file.
```Dockerfile
FROM netboxcommunity/netbox:latest

COPY ./plugin_requirements.txt /opt/netbox/
RUN /usr/local/bin/uv pip install -r /opt/netbox/plugin_requirements.txt

# These lines are only required if your plugin has its own static files.
COPY configuration/configuration.py /etc/netbox/config/configuration.py
COPY configuration/plugins.py /etc/netbox/config/plugins.py
RUN DEBUG="true" SECRET_KEY="dummydummydummydummydummydummydummydummydummydummy" \
    /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py collectstatic --no-input
```
> NOTE: This `SECRET_KEY` is only used during the installation. There's no need to change it.

> NOTE: If your plugins call for any static files, remember to add another `COPY configuration/custom-plugins.py /etc/netbox/config/custom-plugins.py` line to config.

> NOTE: if your plugins call for any static folders, remember to add a `RUN mkdir` in here e.g. `RUN mkdir -p /opt/netbox/netbox/static/netbox_topology_views/img` - See your plugins Wiki for specific details 

### `docker-compose.override.yml`
As its name implies, this file can contain configuration overrides for `docker-compose.yml`

The absolute most basic configuration that you need is as follows. This tells our NetBox Worker and NetBox Housekeeping services to use our new custom image, `Dockerfile-Plugins`
```yaml
services:
  netbox:
    image: netbox:latest-plugins
    pull_policy: never
    ports:
      - 8000:8080
    build:
      context: .
      dockerfile: Dockerfile-Plugins
  netbox-worker:
    image: netbox:latest-plugins
    pull_policy: never
```
## Step 3 - Enable plugins in the configuration

To get plugins to work within NetBox you need to add some configuration to `configuration/plugins.py`. For example, when adding the `netbox-secrets` plugin:

For Netbox > 3.5:

```python
PLUGINS = ["netbox_secrets"]

# PLUGINS_CONFIG = {
#   "netbox_secretstore": {
#     ADD YOUR SETTINGS HERE
#   }
# }
```

or for Netbox < 3.5:
```python
PLUGINS = ["netbox_secretstore"]

# PLUGINS_CONFIG = {
#   "netbox_secretstore": {
#     ADD YOUR SETTINGS HERE
#   }
# }
```

> NOTE: This can differ for every plugin. To learn more about this see the [NetBox documentation](https://netbox.readthedocs.io/en/stable/plugins/#enable-the-plugin).

## Step 4 - Build and Deploy!
Once you've prepared the new Docker Image, now it's time to build it.

Execute the following commands:
```bash
docker compose build --no-cache
docker compose up -d
```

> NOTE: If you have issues with your plugins installing, you can see build output with command: `docker compose --progress plain build --no-cache`

Your new custom NetBox Docker image has been created and is now running, with the required plugins installed.

# Troubleshooting

### Plugin does not load
The error is something like `django.core.exceptions.ImproperlyConfigured: Unable to import plugin nextbox-plugin: Module not found`.

Note that the plugin name for pip can be different from the name used to load the plugin. I.e. `netbox-plugin` for pip and `netbox_plugin` (note the underscore) for the config file.

### Dependencies
Your environment will require the following items installed:
`UV - https://docs.astral.sh/uv/`
`PIP - https://pypi.org/project/pip/`