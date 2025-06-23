# Using a Specific Version of NetBox

In order to use a specific version of NetBox, you need to check out the respective version of NetBox Docker.
[Carefully check the release notes](https://github.com/netbox-community/netbox-docker/releases) to learn which version of NetBox Docker works with which version of NetBox.

Then proceed to checkout the respective NetBox Docker version:

```bash
git checkout 1.0.1
```

The `docker-compose.yml` file is pre-configured to run the `latest` image.
To run a specific version, adjust your `docker-compose.override.yml` file to include the `image:` line, like so:

```yml
version: '3.4'
services:
  netbox:
    image: netboxcommunity/netbox:v3.1.3
  netbox-worker:
    image: netboxcommunity/netbox:v3.1.3
  netbox-housekeeping:
    image: netboxcommunity/netbox:v3.1.3
```

Note that you need to also override the `netbox-worker` and `netbox-housekeeping` service definitions to match.

Now pull the Docker image: `docker compose pull netbox`

## Alternative via `VERSION` variable

To quickly iterate through specific version, you can set the `VERSION` environment variable.

Make sure that your `docker-compose.override.yml` does not override the `image:` line.
Or, if you had to built a custom image due to plugin requirements, re-build that first.
Now set and export the environment-variable `VERSION` before invoking `docker compose`, as shown below.
`VERSION` may be set to the name of
[any tag of the `netboxcommunity/netbox` Docker image on Docker Hub](netbox-dockerhub) or [Quay.io](netbox-quayio).

```bash
export VERSION=v2.7.1
docker compose pull netbox
docker compose up -d
```

[netbox-github]: https://github.com/netbox-community/netbox/releases