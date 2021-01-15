**Important: Also consider [the advice about configuring Netbox for production](configuration#configure-for-production) above!**

You may run this image in a cluster such as Docker Swarm, Kubernetes or OpenShift, but this is advanced level.

In this case, we encourage you to statically configure Netbox by starting from [Netbox's example config file][default-config], and mounting it into your container in the directory `/etc/netbox/config/` using the mechanism provided by your container platform (i.e. [Docker Swarm configs][swarm-config], [Kubernetes ConfigMap][k8s-config], [OpenShift ConfigMaps][openshift-config]).

But if you rather continue to configure your application through environment variables, you may continue to use [the built-in configuration file][docker-config].
**We discourage storing secrets in environment variables**, as environment variable are passed on to all sub-processes and may leak easily into other systems, e.g. error collecting tools that often collect all environment variables whenever an error occurs.

Therefore we *strongly advise* to make use of the secrets mechanism provided by your container platform (i.e. [Docker Swarm secrets][swarm-secrets], [Kubernetes secrets][k8s-secrets], [OpenShift secrets][openshift-secrets]).
[The configuration file][docker-config] and [the entrypoint script][entrypoint] try to load the following secrets from the respective files.
If a secret is defined by an environment variable and in the respective file at the same time, then the value from the secret is used.

* `SUPERUSER_PASSWORD`: `/run/secrets/superuser_password`
* `SUPERUSER_API_TOKEN`: `/run/secrets/superuser_api_token`
* `DB_PASSWORD`: `/run/secrets/db_password`
* `SECRET_KEY`: `/run/secrets/secret_key`
* `EMAIL_PASSWORD`: `/run/secrets/email_password`
* `NAPALM_PASSWORD`: `/run/secrets/napalm_password`
* `REDIS_PASSWORD`: `/run/secrets/redis_password`
* `REDIS_CACHE_PASSWORD`: `/run/secrets/redis_cache_password`
* `AUTH_LDAP_BIND_PASSWORD`: `/run/secrets/auth_ldap_bind_password`

[docker-config]: https://github.com/netbox-community/netbox-docker/blob/release/configuration/configuration.py
[default-config]: https://github.com/netbox-community/netbox/blob/develop/netbox/netbox/configuration.example.py
[entrypoint]: https://github.com/netbox-community/netbox-docker/blob/release/docker/docker-entrypoint.sh
[swarm-config]: https://docs.docker.com/engine/swarm/configs/
[swarm-secrets]: https://docs.docker.com/engine/swarm/secrets/
[openshift-config]: https://docs.openshift.org/latest/dev_guide/configmaps.html
[openshift-secrets]: https://docs.openshift.org/latest/dev_guide/secrets.html
[k8s-secrets]: https://kubernetes.io/docs/concepts/configuration/secret/
[k8s-config]: https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/

## _docker-compose_-based Deployments

If you are about to deploy Netbox using this project's Docker image and _docker-compose_ file on a more permanent basis here you'll find some hints from our community.
**Please make sure you also read the [_Configure for Production_ section of the _Configuration_ wiki page](Configuration#configure-for-production). You need to change the passwords and other secrets!**

### Restart Policy

Add the following to the `docker-compose.override.yml` file. This will ensure, that your containers are started again when the Docker daemon or your server is restarted.

```yml
version: '3.4'
services:
  netbox:
    restart: unless-stopped
  netbox-worker:
    restart: unless-stopped
  nginx:
    restart: unless-stopped
  postgres:
    restart: unless-stopped
  redis:
    restart: unless-stopped
  redis-cache:
    restart: unless-stopped
```
> NOTE: From **version 0.28.0** and above the `nginx` part from the file above must be removed.
### TLS (HTTPS)

We recommend that you deploy TLS.
There are several possibilities to do that.
Because every setup is different and because TLS always requires a domain there is no built-in solution.
Our recommendations:

- Deploy a HTTP server on your host system and reverse-proxy to the Netbox Nginx container.
  Configure TLS on that daemon.
  Make sure that you specify a fixed port in your `docker-compose.override.yml` file for the nginx service, like so:
  ```yaml
  version: '3.4'
  services:
    nginx:
      ports:
        - 8000:8080
  ```
  The target address for the reverse-proxy would in that case be `localhost:8000`.
- Deploy an HTTP server through Docker.
  You can extend the base setup via the `docker-compose.override.yml` file.
  The target server for the reverse proxy would be `nginx:8080`.
> NOTE: From **version 0.28.0** and above the `nginx` service is no longer in use. The traffic must be forwarded to the `netbox` service directly.

## Community-maintained Deployments

* [Helm Chart][netbox-helm] by @bootc
* [Kubernetes objects][netbox-kubernetes] by @CENGN

See also the [Community Contributions wiki page](etbox-community/netbox/wiki/Community-Contributions) of the Netbox project.

[netbox-kubernetes]: https://github.com/CENGN/netbox-kubernetes
[netbox-helm]: https://github.com/bootc/netbox-chart