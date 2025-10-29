Steps :
• Dockerize your application: Create a Dockerfile to containerize your Spring Boot application.
• Build and push to ECR: Build your Docker image and push it to Amazon Elastic Container Registry (ECR).
• Create an ECS cluster: Set up an ECS cluster (either EC2-backed or Fargate).
• Define a task definition: Create an ECS task definition, specifying your Docker image from ECR, resource requirements, and port mappings.
• Run tasks or services: Deploy your application as a standalone task or, for production, create an ECS service to manage scaling and load balancing.
https://www.youtube.com/watch?v=40X6abe5wv0

CICD - flow
![Screenshot 2024-07-11 at 5 23 56 PM](https://github.com/basahota/aws-cicd/assets/25712816/342e97bf-5fbe-490f-bf76-b5bdd33ce415)
