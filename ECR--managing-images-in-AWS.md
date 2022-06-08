## Prerequisite steps for interacting with AWS ECR repository - pushing, pulling, deleting images

1. Check your terminal session is logged into the correct AWS profile, `aws configure list`.
2. Next log into ECR via AWS passing the login details to Docker, run:

> aws ecr get-login-password --region eu-west-2 \
>     | docker login --username AWS --password-stdin \
>     754256621582.dkr.ecr.eu-west-2.amazonaws.com

You should see a following response say you are authorised and logged in. Now you're ready to push, pull, delete images from our repo.

## List all images stored in ECR

1. Make sure you are logged into the correct AWS profile.
2. In terminal run `aws ecr list-images --repository-name <name here>`.

For example, for the `hale-platform-dev` namespace you would type `jotw-content-devs/hale-platform-dev-ecr`

