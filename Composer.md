Composer - the PHP third party dependancy manager (https://getcomposer.org) is a critical piece of infrastructure to our development pipeline. Working either locally or when pushing to prod. It pulls in all the plugins, third-party and custom inbuilt ones that the platform depends on.

As of 21/01/26 we are commiting the composer.lock file in the hale-platform repo so make sure it is always up-to-date.

## Updating `composer.lock` – Quick Guide

1. **Install or update dependencies**

```bash
# Update a specific package
composer update <package-name>

# Update all packages
composer update
