# Overview

The Hale Platform is a [WordPress Multisite](https://www.smashingmagazine.com/2020/01/complete-guide-wordpress-multisite/#:~:text=WordPress%20Multisite%20is%20a%20popular,websites%20from%20a%20single%20dashboard.) instance running on kubernetes.

Key components are made up of:

- A pod with two containers - an NGINX sidecar container and a WordPress/PHP-FPM container.
- A service that routes to the pods on port 8080.
- A connection to a single RDS instance that uses a MariaDB database. All sites are on this DB instance.
- A single s3 bucket to hold all documents and images uploaded to the sites.

Server-side caching has been added to the NGINX sidecar configuration. 

![Blank diagram (2)](https://github.com/ministryofjustice/hale-platform/assets/5774481/60efedc8-e10c-4ce7-904a-36aec6f29753)

## Pod architecture

![Pods (1)](https://github.com/ministryofjustice/hale-platform/assets/5774481/a694d628-a7b5-4b1c-b69a-c41174bea44b)

We use two containers per pod. One is an NGINX sidecar container and second is the WordPress container running PHP-FPM. The NGINX sidecar container is required as it needs to mount in the same directory as WordPress and direct site specific traffic to PHP-FPM running in front of WordPress. We need PHP-FPM as NGINX cannot process PHP natively.

Both containers are official DockerHub images but have been modified to work with multisite, and are located in the root directory of hale-platform.

- [NGINX](https://github.com/ministryofjustice/hale-platform/blob/main/nginx.dockerfile)
- [WordPress](https://github.com/ministryofjustice/hale-platform/blob/main/wp.dockerfile)

## Multisite configurations

In order to launch a WordPress Multisite instance we need to modify the [WordPress official image](https://hub.docker.com/_/wordpress).