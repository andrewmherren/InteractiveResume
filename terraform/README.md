# Terraform Deployment Guide

This configuration deploys your Interactive Resume to AWS at the root of andrewherren.com using CloudFront + S3.

## Deploying (GitHub Actions)

Deploys are manual: after merging to `main`, go to the repo's **Actions** tab → **Deploy** → **Run workflow** (branch `main`). It runs [.github/workflows/deploy.yml](../.github/workflows/deploy.yml): lint, build, sync to S3, invalidate CloudFront. Runs from other branches are refused. Terraform is only needed when the infrastructure itself changes.

It signs in to AWS with GitHub OIDC, so no AWS keys are stored in GitHub. The role (`github-deploy.tf`) trusts only this repo's `main` branch and can only write to the site bucket and invalidate this distribution.

**One-time setup**

1. AWS allows one GitHub OIDC provider per account. Check IAM → Identity providers for `token.actions.githubusercontent.com`. If it exists, set the `github_oidc_provider_arn` variable to its ARN (next to `domain_name` in your Terraform variables); otherwise leave it unset and Terraform creates it.
2. `AWS_PROFILE=personal terraform apply` (creates the provider and the role).
3. In GitHub: **Settings → Secrets and variables → Actions → Variables**, add:
   - `AWS_DEPLOY_ROLE_ARN` = `terraform output -raw github_deploy_role_arn`
   - `CLOUDFRONT_DISTRIBUTION_ID` = `terraform output -raw cloudfront_distribution_id`

**The Godot teaser** is git-ignored, so the workflow leaves `teaser/` in the bucket alone (except the poster image, which is in git). When the teaser changes, upload it yourself, then run the Deploy workflow by hand to refresh the cache:

```bash
npm run update-teaser   # from the repo root, copies Export/ into public/teaser/
AWS_PROFILE=personal aws s3 sync public/teaser/ s3://andrewherren.com/teaser/ --delete
```

## Prerequisites

- Terraform v1.0+
- AWS CLI configured with your profile (`personal`)
- Built site: `npm run build`

## State Backend

State location: `s3://tf.andrewherren.com/terraform/terraform.tfstate`

If you are setting up a new environment, create the state bucket in `us-west-2`, enable versioning/encryption, block public access, then run:

```bash
AWS_PROFILE=personal terraform init -reconfigure
```

## Infrastructure Changes

```bash
# Apply infra changes
AWS_PROFILE=personal terraform apply

# Upload the built site to the bucket root
AWS_PROFILE=personal aws s3 sync ../dist/ s3://andrewherren.com --delete

# Invalidate CloudFront cache
AWS_PROFILE=personal aws cloudfront create-invalidation \
  --distribution-id $(AWS_PROFILE=personal terraform output -raw cloudfront_distribution_id) \
  --paths "/*"
```

## Manual Deploy (Fallback)

Normally the Deploy workflow does this. To deploy app changes by hand without modifying infrastructure:

```bash
# 1. Build the app
npm run build

# 2. Upload to S3 (from the terraform directory)
AWS_PROFILE=personal aws s3 sync ../dist/ s3://andrewherren.com --delete

# 3. Invalidate CloudFront cache to serve fresh content
AWS_PROFILE=personal aws cloudfront create-invalidation \
  --distribution-id $(AWS_PROFILE=personal terraform output -raw cloudfront_distribution_id) \
  --paths "/*"
```

The `--delete` flag removes files from S3 that no longer exist in the build. The CloudFront invalidation typically completes in 1-2 minutes.

## Verify

- https://andrewherren.com
- https://www.andrewherren.com

## Configuration

```hcl
domain_name = "andrewherren.com"
bucket_name = "andrewherren.com"
s3_region = "us-west-2"
```

## Troubleshooting

**"No valid credential sources found"**
- Confirm the profile has keys: `AWS_PROFILE=personal aws sts get-caller-identity`

**"S3 bucket either doesn't exist or you don't have permission"**
- Verify: `AWS_PROFILE=personal aws s3 ls s3://andrewherren.com/`

**CloudFront invalidation fails**
- Confirm outputs: `AWS_PROFILE=personal terraform output`

## Cleanup

```bash
AWS_PROFILE=personal terraform destroy
```

This deletes CloudFront, ACM, and Route53 records, but keeps the S3 bucket.