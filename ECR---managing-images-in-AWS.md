## Prerequisite steps for pushing/pulling images in our ECR repo.

1. `aws configure list` to check and make sure your terminal session is logged into the correct AWS profile.
2. Next log into ECR Run 

> aws ecr get-login-password --region eu-west-2 \
>     | docker login --username AWS --password-stdin \
>     754256621582.dkr.ecr.eu-west-2.amazonaws.com

You should see a following response say you are authorised and logged in. Now you're ready to push, pull, delete images from our repo.

## List all images stored in ECR

`aws ecr list-images --repository-name <name here>`

For example, for the `hale-platform-dev` namespace you would type `jotw-content-devs/hale-platform-dev-ecr`

