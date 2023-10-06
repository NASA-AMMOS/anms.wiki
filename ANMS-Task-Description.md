# ANMS Task Description

This page provides a brief overview of the ANMS and a starting point for potential users and administrators.

## ANMS Overview

The Asynchronous Network Management System (ANMS) is a toolset with a graphical web interface to allow a user to manage remote DTNMA Agents, such as the [reference implementation on Github](https://github.com/JHUAPL/dtnma-tools).

## Environment Expectations

The ANMS is deployed to a single RedHat Enterprise Linux (RHEL) host via Docker containers managed by a Docker Compose [configuration](../blob/main/docker-compose.yml).
The compose configuration pulls its environment from an associated `.env` file used to parameterize the deployment.

All of the host configuration can itself be managed by a Puppet module [anms](../blob/main/puppet/modules/anms) with an example of a simple deployment with default options in [site.pp manifest](../blob/main/puppet/manifests/site.pp).

## Software Dependencies

Because the ANMS is deployed as Docker containers, there are no other specific host software dependencies.

The ANMS is designed and tested to run on an RHEL but could be deployed to other operating systems or container environments, but that is currently an unsupported configuration.

## Documentation

The [ANMS User Guide](https://nasa-ammos.github.io/anms-docs/user-guide/manual.pdf) is the primary documentation for users, and the [ANMS Product Guide](https://nasa-ammos.github.io/anms-docs/product-guide/manual.pdf) is the primary documentation for administrators and maintainers.