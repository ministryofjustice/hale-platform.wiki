Here is a basic record of common tasks related to managing the hale platform.


## Cheatsheet

List out all the secrets in your Kubernetes namespace
<br>`kubectl get secrets`

Show/decode a specific secret
<br>`cloud-platform decode-secret -n <namespace> -s <secret name>`, ie:
<br>`cloud-platform decode-secret -n hale-platform-dev -s ecr-repo-hale-platform-dev`