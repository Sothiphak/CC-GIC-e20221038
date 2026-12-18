# Lab 10 — Provisioning AWS with Infrastructure as Code

- **Student:** Sopheap Sothiphak (e20221038)
- **Region:** us-east-1 (AWS Academy Learner Lab)

## Part 10.1 — AWS CloudFormation

### Task 1–2: Template overview
The starter template (`cloudformation/CloudFormation_Lab_Template.yaml`) has `Parameters` (`EC2InstanceType`, `EC2AMI`), `Resources` (`SecurityGroup` with ports 22 and 80, `Instance` running httpd via user data) and `Outputs` (`InstanceEndpoint`). `InstanceRole` and `InstanceProfile` are commented out because the Learner Lab does not allow creating IAM roles.

### Task 3: Create the stack `cf-lab-stack`
Uploaded the template, kept the default parameters, and waited for `CREATE_COMPLETE`.

![Resources](images/01-cf-resources.png)

### Task 4: Test and update
Opened the `InstanceEndpoint` output.

![Outputs](images/02-cf-outputs.png)
![Browser](images/03-cf-browser.png)

Ran `curl localhost` from EC2 Instance Connect: it printed *Hello World from Educative*.

Updated the stack with `CloudFormation_Lab_Updated_Template.yaml` (adds `SecondSecurityGroup`, `SecondInstance`, output `SecondInstanceEndpoint`). The change set preview listed `SecondSecurityGroup` and `SecondInstance` as **Add**, and `Instance` as **Modify** (replacement: conditional). The status reached `UPDATE_COMPLETE`. The first instance kept its ID (`i-07ced2e21730ecffe`) and was updated in place; its public DNS name changed because the update restarted it. The second endpoint showed *Hello World from Second Instance*.

![Updated resources](images/04-cf-updated-resources.png)
![Updated outputs](images/05-cf-updated-outputs.png)
![Second instance](images/06-cf-second-browser.png)

### Clean up
Deleted `cf-lab-stack`; both instances and both security groups were removed.

### Reflection
A stack update compares the new template with the current stack and changes only what differs: here it added a second security group and instance and modified the first instance in place, instead of deleting and rebuilding everything. Because the whole infrastructure is described in a template, the same stack can be created, updated and deleted repeatedly with identical results, which removes the manual console clicks where mistakes happen. Deleting the stack also removed every resource it created in one action, so nothing was left running in the Learner Lab.

## Part 10.2 — Terraform

(To be completed.)