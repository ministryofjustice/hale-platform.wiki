We manage a number of domains for our sites on the hale platform. 

All our domains can be found in our [ingress file](https://github.com/ministryofjustice/hale-platform/blob/main/helm_deploy/wordpress/templates/ingress.yaml).

## Add a new domain

1. Add the domain and TLC record to the CloudPlatforms Environments repo.
2. When you're ready to go "live", add the domain to our ingress file (in both sections the cert and route).

## Troubleshooting

Make sure you don't use too long a string in your record!

If your string is too long in the record you need to add `\"\"` in the middle of the string. For example:

See this PR 
[https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files](https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files)