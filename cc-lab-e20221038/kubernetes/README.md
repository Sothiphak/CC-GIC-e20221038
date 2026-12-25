# Submission — Kubernetes and Amazon EKS

- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Learner Lab user name:** voclabs/user5623366=SOPHEAP_SOTHIPHAK
- **Date completed:** 2026-12-25

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://a9093334ba0434f99ba39d59398f36f1-2106033914.us-east-1.elb.amazonaws.com:8080`
- **Tested by:** Team 2, 7 of 7 tests passed

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?

   The **Deployment**, through the ReplicaSet it manages. Kubernetes keeps comparing the desired state (`replicas: 3`) with the running pods that match the label `app: tickets-web`. After the delete there were only two, so it created a new one.
2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?

   `kubectl scale` changed only the live cluster, while `deployment.yaml` still said `replicas: 3`. `kubectl apply` made the cluster match the file again. To keep five pods, set `replicas: 5` in the file and apply it.
3. The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.

   During a rolling update, a new pod receives traffic only after its `readinessProbe` on `/whoami` succeeds, and Kubernetes waits for that before it goes on replacing old pods. So ready pods are always available. The 3-second `preStop` delay also lets requests already on their way to an old pod finish.
4. `service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?

   On my computer, the `LoadBalancer` Service was published by Docker Desktop at `localhost:8080`. On AWS, the same file made AWS create an Elastic Load Balancer with a public DNS name, listening on port 8080 and forwarding to the pods.
5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.

   On EKS I had to manage the worker nodes: instance type, number of nodes and draining a node. With ECS on Fargate, AWS manages the servers. One advantage of Kubernetes is portability: the same YAML files ran on my computer and on AWS, with only the image address changed.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [x] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [x] ECR repository `tickets-web` deleted.
- [x] No EC2 instance is running.
- [x] Local application deleted and the Docker Desktop cluster stopped.
