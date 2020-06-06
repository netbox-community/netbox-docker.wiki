This document describes two different intentions:

- *Enhance the image*: Adjust the existing Docker image to the needs of your organization.
  This can reduce the number of environment variables you have to configure or you can ship a default configuration by embedding your _initializer_ yaml files.
- *Build the image from scratch*: This is mostly useful to you when you work on `netbox-docker` itself.

## Which build do you need?

**tl;dr: You need the _[Enhance the image](#enhance-the-image)_ build.**

- Custom Configuration File: [Enhance the image](#enhance-the-image)
- Additional Files: [Enhance the image](#enhance-the-image)
- Custom Nginx Configuration: Either build your own _nginx_-based Docker image or [enhance the _netbox-docker_ image](#enhance-the-image)
- Netbox Plugin: [Enhance the image](#enhance-the-image)
  - ⚠️ See the extra guide [Using Netbox Plugins](Using-Netbox-Plugins)
- Develop Netbox: [Build the Image from Scratch](#build-the-image-from-scratch)
- Example using Netbox Plugins: [Using Netbox Plugins](https://github.com/netbox-community/netbox-docker/wiki/Using-Netbox-Plugins)

## Enhance the Image

The purpose of enhancing the image is usually to embed additional scripts, change the default configuration file or add a Netbox plugin.
This usually works by using the `netboxcommunity/netbox` image as base image:

```Dockerfile
FROM netboxcommunity/netbox:v2.6.6

COPY my_configuration.py /etc/netbox/config/configuration.py
COPY my_startup_scripts/ /opt/netbox/startup_scripts/
COPY my_initializers/ /opt/netbox/initializers/
COPY my_reports/ /etc/netbox/reports/
COPY my_scripts/ /etc/netbox/scripts
```

You don't have to add all the files.
Usually you will only copy (and maybe overwrite) the files which you need to adjust.

## Build the Image from Scratch

**Hint: Unless you work on Netbox itself there should be no reason for re-building the image from scratch for your own purposes.**

The `netbox-docker` Docker image has a rather complex build system.
That's why all of the complexity is captured in a few build scripts:

- `build.sh`:
  This is **the main build script**.
  It is called by all the other scripts.
  Run `./build.sh --help` to see all the options.
- `build-next.sh`:
  Builds the `master` Git branch as `latest`, the `develop` Git branch as `snapshot` and the `develop-*` branches as `develop-*`.
- `build-latest.sh`:
  Queries Github to get the most recent tag.
  When launched with `PRERELEASE=true` it will build a pre-release tag (usually beta releases) *if* the version of the pre-release is newer than the newest release tag.
  This produces a version like `v2.6.6` and also tags `v2.6`.

### Build Targets

The Docker file knows multiple build targets:

- **`builder`**: It's goal is to compile all the Python dependencies. Thereby the other targets can be kept slimmer because they don't need to have all the build dependencies installed. It's also good for caching.
- **`main`**: Extends `builder` and adds all the Netbox code and all the configuration files.
- **`ldap`**: Extends `main` and adds ldap-related dependencies and configuration files.

### Automatic Build

There are automatic builds configured based on Github Actions, which are trigger once a day and on every commit to the `master` branch of `netbox-docker`.

The automatic build relies on the same `/build*.sh` files as described above.