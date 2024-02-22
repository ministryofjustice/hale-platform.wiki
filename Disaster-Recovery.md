# Runbooks

## I want to restore a file to a previous version
You need to download the version you would like to go back to and then reupload the file.

1. Verify on the AWS console that a backup version exists
2. Connect to the service pod `$ kubectl exec -n $namespace --stdin --tty $pod_name -- /bin/sh`
3. Once connected, run `aws s3api list-object-versions --bucket bucketname --prefix path/to/file`. This will list all versions of the file in chronological order by LastModified date. 
4. Download the file version you want to recover `aws s3api get-object --bucket bucketName --key path/to/file --verion-id version /tmp/outputFilename`
_the version id can be obtained in step 3_
5. Upload the file back into S3 `aws s3api put-object --bucket bucketName text-content --key ath/to/file/in/bucket.txt --body /tmp/outputFilename`
***