# Hi, I'm Abdirihim 👋

**Aspiring Cloud / DevOps Engineer based in London.** Computer Science graduate (Queen Mary University of London) building production-style infrastructure on AWS with Terraform, Docker and GitHub Actions.

I like taking something that works by hand and making it repeatable, secure and boring to deploy: infrastructure as code, keyless CI/CD, automated checks, and documentation someone else can follow.

- 🔧 Currently: hands-on DevOps engineering programme at CoderCo
- 📚 Working towards: HashiCorp Terraform Associate, then AWS Solutions Architect Associate
- 🔎 Looking for: my first Junior DevOps / Cloud / Platform Engineer role
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/abdirihimabdi) · abdirahima1@hotmail.com

---

## ⭐ Featured project: [HeaderCheck on AWS ECS](https://github.com/AbdirahimGit/ECS-HeaderCheck-Project)

A containerised web service that grades a website's HTTP security headers and TLS certificate, running on ECS Fargate and delivered by a fully automated pipeline. I owned the infrastructure, Docker build and CI/CD on a team project.

- **Zero-downtime migration** from a console-built stack to 4 modular Terraform modules, using a parallel stack, `moved` blocks and a tested DNS cutover
- **Keyless CI/CD** with GitHub Actions and OIDC: a read-only plan role for pull requests and a deploy role limited to `main`
- **Security gates:** Grype scan blocks fixable High/Critical CVEs, the image is health-tested before push, and every release is smoke-tested live
- **Safe releases:** immutable Git-SHA image tags, plan-then-apply, ECS deployment circuit breaker, and a check that the new image is actually running
- **Cost-aware:** measured at ~$86/month running; a confirmed destroy-and-rebuild workflow takes it under $1/month when idle

---

## 🗂️ Other projects

| Project | What it shows |
|---|---|
| [Terraform WordPress on AWS](https://github.com/AbdirahimGit/TerraformWordpressProject) | A full WordPress stack on EC2 provisioned with Terraform, with security groups and user data |
| [EC2 with Cloud-Init and Terraform](https://github.com/AbdirahimGit/EC2-Cloud-Init-Project) | A VPC and EC2 instance built in Terraform, configured on first boot with cloud-init and NGINX |
| [Custom VPC with NAT and bastion](https://github.com/AbdirahimGit/AWS-vpc-project) | Public and private subnets, a NAT gateway for outbound-only traffic, and bastion SSH access |
| [Application Load Balancer](https://github.com/AbdirahimGit/AWS-ALB-Project) | Two web servers across two AZs behind an ALB, reachable only through the load balancer |
| [S3 + CloudFront static site](https://github.com/AbdirahimGit/AWS-s3-cloudfront-project) | A serverless static website on S3, served over HTTPS through CloudFront with caching checks |
| [Docker Compose: Flask, Redis, Nginx](https://github.com/AbdirahimGit/docker-learning) | A multi-container app with a reverse proxy, persistent storage and service networking |

---

## 🧰 Tools I use

**Cloud:** AWS (ECS, Fargate, ECR, EC2, VPC, IAM, ALB, Route 53, ACM, S3, CloudFront, CloudWatch) · Azure (foundational)
**Infrastructure as code:** Terraform
**CI/CD:** GitHub Actions, OIDC
**Containers & security:** Docker, Docker Compose, Grype
**Languages & systems:** Python, Bash, Linux, networking (DNS, TLS, load balancing)
