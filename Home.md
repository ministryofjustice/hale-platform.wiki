# Overview

The Hale Platform is a WordPress Multisite instance that runs both locally and in CloudPlatforms. 

This wiki guidance will focus on the CloudPlatforms architecture. For guidance on using the platform locally, go to the [local development](https://github.com/ministryofjustice/hale-platform/wiki/Local-development) page.

## Key components

When running on kubernetes, the key components are made up of:

- A pod with two containers - an NGINX sidecar container and a WordPress/PHP-FPM container.
- A service that routes to the pods on port 8080.
- A connection to a single RDS instance that uses a MariaDB database. All sites are on this DB instance.
- A single s3 bucket to hold all documents and images uploaded to the sites.

Server-side caching has been added to the NGINX sidecar configuration. 

![Blank diagram (2)](https://cdn.websitebuilder.service.justice.gov.uk/uploads/sites/60/2026/07/hale-platform-architecture-overview-july-2026.png)

## Pod architecture

![Pods (1)](https://cdn.websitebuilder.service.justice.gov.uk/uploads/sites/60/2026/07/Website-Builder-Pod-Architecture-Diagram.png)

We use two containers per pod. One is an NGINX sidecar container and second is the WordPress container running PHP-FPM. The NGINX sidecar container is required as it needs to mount in the same directory as WordPress and direct site specific traffic to PHP-FPM running in front of WordPress. We need PHP-FPM as NGINX cannot process PHP natively.

Both containers are official DockerHub images but have been modified to work with multisite, and are located in the root directory of hale-platform.

- [NGINX](https://github.com/ministryofjustice/hale-platform/blob/main/nginx.dockerfile)
- [WordPress](https://github.com/ministryofjustice/hale-platform/blob/main/wp.dockerfile)

## Web Application Firewall (WAF)

Hale Platform uses a WAF to filter and monitor http traffic to the platform. Further information can be found in CloudPlatforms [WAF guidance documentation](https://user-guide.cloud-platform.service.justice.gov.uk/documentation/networking/modsecurity.html#modsecurity-web-application-firewall).

## Microservices

See what [microservices](https://github.com/ministryofjustice/hale-platform/wiki/Microservices) we run alongside this application.

## Multisite configurations

In order to launch the site as a WordPress Multisite instance, we need to add our [own script](https://github.com/ministryofjustice/hale-platform/blob/main/opt/scripts/config.sh) to the [WordPress official image](https://hub.docker.com/_/wordpress) entrypoint which allows us to add in everything that turns a normal WP site into a multisite. It is added in the image under [entrypoint](https://github.com/ministryofjustice/hale-platform/blob/main/wp.dockerfile#L71).

Any variables or secrets required for the application to work, are loaded in by GitActions via a Helm chart.