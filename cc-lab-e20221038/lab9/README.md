# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Learner Lab user name:** voclabs/user5623366=SOPHEAP_SOTHIPHAK
- **Build environment used:** EC2 instance (Cloud9 was not permitted in my Learner Lab)
- **Date completed:** 26 December 2026

---

## 1. Image in ECR

![ECR repository with the latest image](images/01-ecr-image.png)

## 2. Target group health

![Two healthy targets](images/02-target-health.png)

## 3. ECS service

![ecs-demo-service with 2 running tasks](images/03-ecs-service.png)

## 4. Load balancer

![ecs-demo-alb details](images/04-load-balancer.png)

## 5–6. Application in two Availability Zones

![Zone us-east-1a](images/05-app-zone-a.png)

![Zone us-east-1b](images/06-app-zone-b.png)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

1. Put these in the order they happen and say what each does: `docker push`, `docker build`, `docker login`, `docker tag`.

   1. `docker login` signs Docker in to my ECR registry with a temporary password from `aws ecr get-login-password`.
   2. `docker build` creates the image `ecs-container-repo` from the Dockerfile and app files.
   3. `docker tag` gives that image a second name that contains the ECR repository URI.
   4. `docker push` uploads the image layers to the repository named in that tag.

   Login only has to happen before the push, so building first would also work.
2. What is the difference between the ECR **repository**, the ECS **task definition**, a **task** and the ECS **service**?

   - The **repository** stores the container images.
   - The **task definition** is the versioned blueprint: image, CPU, memory, port and IAM roles.
   - A **task** is one running copy of that blueprint.
   - The **service** keeps the wanted number of tasks running (2 here), replaces failed ones and registers them in the target group.
3. `ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?

   The request times out, because the security group drops traffic that does not come from `alb-sg`. I checked this with `curl` from CloudShell against a task's public IP: it gave up after 8 seconds (exit code 28). The rule is safer because users can only reach the app through the load balancer, so nobody can bypass it or probe the containers directly.
4. Why must the target group use the target type **IP addresses** for Fargate tasks?

   A Fargate task has no EC2 instance that I manage, so there is no instance ID to register. In `awsvpc` mode each task gets its own network interface with a private IP, and the load balancer sends traffic to that IP.
5. Stop one of the two tasks in the console (optional). What does the service do, and why?

   I did not run this optional step. I expect the service to start a replacement task, because the running count would drop below the desired count of 2, and to register the new IP in the target group.

## Problems and how I solved them (optional)

- Creating a Cloud9 environment failed with a permission error, so I used the EC2 build instance from the lab's fallback.
- The first build instance could not be reached because it was in a private subnet of the default VPC. I launched a new one in the public us-east-1a subnet and used the public subnets for the load balancer and tasks.
- EC2 Instance Connect in the browser did not connect, so I connected with SSH from CloudShell.
- The first `create-cluster` call failed because the ECS service-linked role did not exist yet. Running it again worked.

## AI note (optional)

I used Claude to run the lab: it created the resources with the AWS CLI in CloudShell, built and pushed the image, and drafted these answers. One thing it suggested was to check which subnets route to the internet gateway. The route table output showed that the unreachable instance's subnet had only a local route.

## Clean up

- [ ] ECS service and cluster deleted.
- [ ] Load balancer and target group deleted.
- [ ] Cloud9 environment (or EC2 build instance) deleted.
- [ ] ECR repository deleted.
- [ ] Security groups `ecs-task-sg` and `alb-sg` deleted.
