# Frontend deployment

This frontend is a Vite SPA deployed as a Docker container to the existing EC2 instance.

## Flow

1. GitHub Actions runs on push to `main`.
2. The workflow installs dependencies, lints, and builds the app.
3. The workflow builds a Docker image and pushes it to the existing ECR repo `rozgar24x7/dev/frontend`.
4. GitHub Actions connects to the EC2 host over SSH.
5. The EC2 host pulls the new image from ECR and restarts the `rozgar24x7-frontend` container.

## GitHub secrets

Add these repository secrets before enabling the workflow:

- `AWS_ROLE_TO_ASSUME`
- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_PRIVATE_KEY`

## Required AWS permissions

The role in `AWS_ROLE_TO_ASSUME` needs at minimum:

- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:BatchGetImage`
- `ecr:CompleteLayerUpload`
- `ecr:DescribeImages`
- `ecr:DescribeRepositories`
- `ecr:GetDownloadUrlForLayer`
- `ecr:InitiateLayerUpload`
- `ecr:ListImages`
- `ecr:PutImage`
- `ecr:UploadLayerPart`

## Important note

The current Terraform networking for the dev EC2 instance allows SSH, but not public HTTP/HTTPS when CloudFront is disabled. The container can deploy successfully and still not be publicly reachable until you open `80/443` or put CloudFront/another proxy in front of it.
