We manage a number of domains for our sites on the hale platform. 

All our domains can be found in our [https://github.com/ministryofjustice/hale-platform/blob/main/helm_deploy/wordpress/templates/ingress.yaml](https://github.com/ministryofjustice/hale-platform/blob/main/helm_deploy/wordpress/templates/ingress.yaml).


## Troubleshooting

Make sure you don't use too long a string in your record!

If your string is too long in the record you need to add `\"\"` in the middle of the string. For example:

See this PR 
[https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files](https://github.com/ministryofjustice/cloud-platform-environments/pull/16955/files)