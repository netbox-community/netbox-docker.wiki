Welcome to the NetBox Docker wiki!

**This wiki is a community project. Everyone is invited to share their knowledge and enhance/correct the pages.**

These are currently the most relevant topics in this wiki:

## Basics

  * [Getting Started](Getting-Started): How to get started with NetBox Docker for a local installation.
  * [Configuration](Configuration): General information about how to configure the Docker image. **Read for production use!**
  * [Troubleshooting](Troubleshooting): Useful tips and tricks when something goes wrong. Also covers basic backup techniques and upgrading.
  * [How To Update](Updating): Describes the intended way to update the project.

## Advanced

  * [Deployment](Deployment): What to consider when using NetBox Docker **in production**, e.g. when deploying to Kubernetes.
  * [Using a specific Version](Version): Describes how to run a specific version of NetBox.
  * [LDAP](LDAP): How to use the LDAP variant.
  * [NAPALM Configuration](NAPALM-Configuration): How to use the NAPALM feature of NetBox with the Docker image.
  * [TLS](TLS): How to configure TLS for NetBox
  * [Monitoring](Monitoring): Learn how to use [Prometheus][prometheus] and [Grafana][grafana] to monitor your NetBox Docker instance.

[prometheus]: https://prometheus.io/
[grafana]: https://grafana.com/grafana/

## Customizing
  * [Initializers](Initializers): Initialize NetBox with information (aka Seeds), useful when developing for/with NetBox.
  * [Startup Scripts](Startup-Scripts): How to write custom scripts that run on startup of the Docker image.
  * [Custom Reports & Scripts](Custom-Reports-&-Scripts): Add custom python reports to the Docker image.
  * [Build Image](Build): Build custom images and extend the existing images.
  * [NetBox Plugins](Using-Netbox-Plugins): How to use NetBox Plugins with NetBox Docker

## Contributor and Maintainer Guides
  * [Project Principles](Project-Principles): Describes the principles this project is trying to apply.
  * [Release](Release): Describes how to cut a release.
  * [Branching Model](Branching-Model): Explains the branches in this repo.