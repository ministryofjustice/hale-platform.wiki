We manage a number of domains for our sites on the hale platform. 

All our domains can be found in our [ingress file](https://github.com/ministryofjustice/hale-platform/blob/main/helm_deploy/wordpress/templates/ingress.yaml).

## Add a new domain

1. Add the TLC record and DNS zone route53 file to the CloudPlatforms Environments repo.
2. When you're ready to go "live", add the domain to our ingress file (in both sections the cert and route).

## Add subdomain

If we manage the domain in CloudPlatforms, we can make use of their wildcard subdomain policy and add our own subdomain. For example, https://cym.victimandwitnessinformation.org.uk/ . Steps to do this:

1. Add the wildcard TLS cert in CloudPlatforms - hale-platform-prod . *You don't need to add its own DNS zone route53 file as it will use the parent. 
2. Add it into our ingress file for the platform.

## Troubleshooting

Make sure you don't use too long a string in your record!

If your string is too long in the record you need to add `\"\"` in the middle of the string. For example:

See this PR 
[https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files](https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files)