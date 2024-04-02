# Runbooks

## I want to restore a file to a previous version
You need to download the version you would like to go back to and then reupload the file.

1. Verify on the AWS console that a backup version exists
2. Connect to the service pod `$ kubectl exec -n $namespace --stdin --tty $pod_name -- /bin/sh`
3. Once connected, run `aws s3api list-object-versions --bucket bucketname --prefix path/to/file`. This will list all versions of the file in chronological order by LastModified date. 
4. The next step is to delete all previous versions until you get to the one you would like to roll back to.
5. To delete a version run `aws s3api delete-object --bucket bucketname --key path/to/file --version-id versionId`
***