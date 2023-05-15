Overview

The Hale Platform is a [WordPress Multisite](https://www.smashingmagazine.com/2020/01/complete-guide-wordpress-multisite/#:~:text=WordPress%20Multisite%20is%20a%20popular,websites%20from%20a%20single%20dashboard.) instance running on kubernetes.

Its key components are made up of:

- A NGINX container and a WordPress/PHP-FPM container running in a pod.
- A connection to RDS that uses a MariaDB database.
- A s3 bucket to hold documents and images uploaded to the site.

