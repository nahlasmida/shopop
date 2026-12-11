# Prometheus vs CloudWatch

Prometheus watches what happens inside Kubernetes (pods, containers, restarts).
Example: the PodCrashLooping alert fires when a pod in retail restarts more than 2 times in 10 minutes.

CloudWatch watches the AWS infrastructure (EC2 nodes, load balancers, Lambda).
Example: the shopops-node-cpu-high alarm watches node CPU and, through SNS, triggers the Lambda that records the incident in DynamoDB and S3.
