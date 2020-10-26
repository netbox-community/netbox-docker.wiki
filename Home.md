Welcome to the netbox-docker wiki!

This wiki is a community project. Everyone is invited to share her/his knowledge and edit the pages freely.

These are currently the most relevant topics in this wiki:

## Basics

  * [Getting Started](Getting-Started): How to get started with Netbox Docker for a local installation.
  * [Configuration](Configuration): General information about how to configure the Docker image. **Read for production use!**
  * [Troubleshooting](Troubleshooting): Useful commands when something goes wrong, also covers basic backup techniques and upgrading.

## Advanced

  * [Deployment](Deployment): What to consider when using Netbox Docker **in production**, e.g. when deploying to Kubernetes.
  * [LDAP](LDAP): How to use the LDAP variant.
  * [NAPALM Configuration](NAPALM-Configuration): How to use the NAPALM feature of Netbox with the Docker image.
  * [TLS](TLS): How to configure TLS for Netbox
  * [Monitoring](Monitoring): Learn how to use [Prometheus][prometheus] and [Grafana][grafana] to monitor your Netbox Docker instance.

[prometheus]: https://prometheus.io/
[grafana]: https://grafana.com/grafana/

## Customizing
  * [Initializers](Initializers): Initialize Netbox with information (aka Seeds), useful when developing for/with Netbox.
  * [Startup Scripts](Startup-Scripts): How to write custom scripts that run on startup of the Docker image.
  * [Custom Reports](Custom-Reports): Add custom python reports to the Docker image.
  * [Build Image](Build): Build custom images and extend the existing images.
  * [Netbox Plugins](Using-Netbox-Plugins): How to use Netbox Plugins with Netbox Docker

## Contributor and Maintainer Guides
  * [Project Principles](Project-Principles): Describes the principles this project is trying to apply.
  * [Release](Release): Describes how to cut a release.
  * [Branching Model](Branching-Model): Explains the branches in this repo.