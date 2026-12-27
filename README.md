# AWS S3 + CloudFront Static Website Deployment with Terraform

Terraform learning example for an S3 bucket and CloudFront distribution. The infrastructure code originates from [Project-AWS by Ahmet Nasri](https://github.com/Ahmetnasri/Project-AWS), under the Apache 2.0 license. The original implementation and contributor history are preserved. This repository changes the default bucket name and provides additional documentation; it is not an independently authored infrastructure design. The S3 policy permits public object reads and the bucket-level public-access blocks are disabled (account-level settings may still prevent access). The CloudFront custom origin uses HTTP. This inherited educational lab is not a secure production configuration, regardless of the historical repository name. No live AWS deployment, endpoint behavior or effective viewer TLS minimum is established by this documentation.

## Architecture

```mermaid
flowchart LR
    User["Client Browser"] -->|"HTTP redirected to HTTPS"| CF["Amazon CloudFront CDN\n(redirect-to-https, GET/HEAD allowed)"]
    CF -->|"HTTP-only origin fetch"| S3["Amazon S3 Bucket\n(index.html / error.html)"]
```

### Provisioned Resources (main.tf)
- **aws_s3_bucket.s3bucket**: S3 bucket tagged (Name = StaticWebsite, Environment = Dev) storing index.html and error.html.
- **aws_s3_bucket_website_configuration.website_config**: Configures index.html as the root document and error.html for 4xx/5xx routing.
- **aws_s3_bucket_public_access_block.allow_public & aws_s3_bucket_policy.public_policy**: Grants read-only s3:GetObject access on ${aws_s3_bucket.s3bucket.arn}/*.
- **aws_cloudfront_distribution.cdn**: Global edge distribution configured with `redirect-to-https` for viewers and GET/HEAD methods; cookies and query strings are not forwarded.

## How to Deploy

### Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.0
- AWS CLI configured with least-privilege IAM credentials (aws configure)

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/BrailleNshuti/Secure-Static-Website-Deployment-on-AWS-using-Terraform.git
   cd Secure-Static-Website-Deployment-on-AWS-using-Terraform
   ```
2. **Initialize and validate**
   ```bash
   terraform init
   terraform fmt -check
   terraform validate
   ```
3. **Plan and apply**
   ```bash
   terraform plan -var="aws_region=eu-central-1" -var="s3_bucket_name=<unique-bucket-name>" -out=tfplan
   terraform apply tfplan
   ```
4. **Tear down when finished**
   ```bash
   terraform destroy -var="aws_region=eu-central-1" -var="s3_bucket_name=<unique-bucket-name>"
   ```

## Cost Breakdown (EU-Central-1 / US-East-1)

| Service | Pricing Dimension | Low-Traffic / Portfolio Estimate |
|---|---|---|
| **Amazon S3** | Storage ($0.023/GB/mo) + GET requests ($0.0004 / 1,000) | < .05 / month (< 10 MB assets) |
| **Amazon CloudFront** | First **1 TB/month** data transfer out + **10,000,000** HTTP/HTTPS requests | **$0.00 / month** (AWS Free Tier always-free allowance) |
| **Total** | Idle / portfolio traffic (< 10k visits/mo) | **< $0.10 / month** |

## Security Choices & Production Hardening

1. **Viewer HTTPS redirect**: `viewer_protocol_policy = "redirect-to-https"` configures redirects for HTTP viewer requests, but the initial request may be plaintext. The distribution uses the default CloudFront certificate; the effective minimum viewer TLS version has not been verified. `origin_protocol_policy = "http-only"` means the CloudFront-to-S3 origin is configured for HTTP, not end-to-end TLS.
2. **Restricted viewer requests**: The configured methods are GET and HEAD. Query strings are not forwarded (`query_string = false`), and cookies are not forwarded (`forward = "none"`). These settings alone do not establish cache effectiveness or protection against cache-key poisoning.
3. **No credentials specified in the provider block**: `main.tf` sets the AWS region and leaves credential resolution to the AWS provider (for example, environment variables, shared profiles or supported role credentials). `.gitignore` excludes `.terraform/` and Terraform state files. Never commit credentials or sensitive variable files; the current ignore list does not cover every such file.
4. **Public S3 Website Endpoint vs. CloudFront Origin Access Control (OAC)**:
   - *Current lab configuration (main.tf)*: Uses S3 static website hosting with a read-only public `s3:GetObject` bucket policy; CloudFront uses the regional bucket domain as its custom origin, not the S3 website endpoint. Error-page behavior through CloudFront is not verified.
   - *Production hardening path*: Set all four aws_s3_bucket_public_access_block flags to `true`, replace the custom HTTP origin with aws_cloudfront_origin_access_control (SigV4 signing), and restrict the S3 bucket policy principal strictly to cloudfront.amazonaws.com (AWS:SourceArn matching the distribution ARN) so users cannot bypass CloudFront.