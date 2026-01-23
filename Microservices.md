In order to support specific functionality required by some of our sites, we run microservice pods along with the WordPress/Nginx pods in the namespace.

These microservices are:
- Service pod - Interface for running aws cli commands against resources in the cluster.
file that our WP [wp job feed importer](https://github.com/ministryofjustice/feed-importer) can use.
- WordPress cron - Triggers the built-in WordPress cron so that even if there is no traffic on the site, cron will run.

## Deprecated
- [FeedParser](https://github.com/ministryofjustice/feed-parser) - Designed to retrieve the Oleeo job feed and parse that data into a JSON 