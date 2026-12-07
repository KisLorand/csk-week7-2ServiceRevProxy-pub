# Two services behind an nginx reverse proxy on Amazon EKS

Two small Python (Flask) services run on an Amazon EKS cluster behind an nginx reverse proxy. A public AWS Network Load Balancer sends traffic to nginx, and nginx routes each request to the right service by its URL path.

Everything is code:
- **Terraform** creates the AWS infrastructure.
- **A Helm chart** deploys the application.
- **GitHub Actions** builds the images and deploys the chart, authenticating to AWS with OIDC (no stored AWS keys).

> Built as the week 7 assignment of my DevOps course.  
> I also used this project for the following weeks, where I added the OIDC for Github Actions
    and tried out using a Helm chart for the Kubernetes resources.
