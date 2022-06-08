First, go into the namespace on CloudPlatforms you wish to work from. Each namespace and resource in the namespace has its own AWS profile and credentials.

Lets say, you want to login to ECR in the hale-platform-dev-ecr namespace.

1. Using `kubectx` and `kubens` or another tool, navigate to the CloudPlatform k8s cluster. If you've never done this before you may have to go through the steps in the CloudPlatform help docs to get authorised. 

Go to the namespace you want to work from. Run the following command to get the required secrets
`cloud-platform decode-secret -n hale-platform-dev -s ecr-repo-hale-platform-dev`

Use these secrets now to create (if you haven't done so already) a profile on your local machine.

2. Go to the root of your local machine and go into the .aws folder. Using the above secrets create a profile in both the config and credential files.

For example, 

> [hale-platform-ecr]
>  output=json
>  region=eu-west-2

and 

> [hale-platform-ecr]
>  aws_access_key_id=<id here>
>  aws_secret_access_key=<key here>

3. In your terminal you want to run something like `export AWS_PROFILE=hale-platform-ecr` but using the name you used in step two. This will set your profile to use all the credentials and secrets for that specific AWS resource.

4. If all worked you should be able to run `aws configure list` and see your new profile. Remember this only lasts for the duration of your terminal window.

You should be configured and ready now to access the AWS resource in CP.