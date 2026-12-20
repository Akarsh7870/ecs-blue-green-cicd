# Production CI/CD — Blue-Green Deployment on AWS ECS
Post-MSc DevOps project: a production-style pipeline deploying a containerised service to AWS ECS Fargate with blue-green deployment via CodeDeploy. New versions receive a test traffic shift first; failed health checks trigger automatic rollback to the previous task set, giving zero-downtime releases.

**Stack:** GitHub Actions, Docker, Amazon ECR, ECS Fargate, CodeDeploy, Application Load Balancer, IAM (OIDC, no long-lived keys).
