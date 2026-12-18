# Cloud Lab 10 Submission — Infrastructure as Code

- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Learner Lab user name:** SOPHEAP_SOTHIPHAK
- **Where I ran Terraform** (Windows/WSL/macOS/Linux, Terraform version): Ubuntu Linux, Terraform v1.13.5, AWS provider v5.100.0
- **Date completed:** 2026-12-18

---

## Part 10.1 — AWS CloudFormation

### Stack created

Created `cf-lab-stack` from the starter template in `us-east-1`. It reached `CREATE_COMPLETE`, and the Resources tab lists the `Instance` and the `SecurityGroup`.

![Stack resources](images/01-cf-resources.png)

The Outputs tab shows `InstanceEndpoint`, the public DNS name of the instance on port 80.

![Stack outputs](images/02-cf-outputs.png)

The endpoint opens a page saying *Hello World from Educative*, so the web server started from the user data. `curl localhost` from EC2 Instance Connect printed the same text.

![First instance in the browser](images/03-cf-browser.png)

### Stack updated

Updated the stack with the second template. The status reached `UPDATE_COMPLETE` and the Resources tab now lists four resources, including `SecondSecurityGroup` and `SecondInstance`.

![Resources after the update](images/04-cf-updated-resources.png)

The Outputs tab now has both `InstanceEndpoint` and the new `SecondInstanceEndpoint`.

![Outputs after the update](images/05-cf-updated-outputs.png)

The second endpoint shows *Hello World from Second Instance*, so the new instance runs its own web server.

![Second instance in the browser](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

---

## Part 10.2 — Terraform

### S3 bucket, object and policy

`terraform apply` created the bucket `my-bucket-e20221038` with its ownership controls, public access block and `public-read` ACL; `terraform state list` shows the four resources.

![terraform apply: bucket](images/07-tf-s3-apply.png)

`terraform apply` uploaded `index.html` as `aws_s3_object.my_object` (content type `text/html`).

![terraform apply: index.html](images/08-tf-object-apply.png)

`aws s3 ls` lists `index.html` (216 bytes) in the bucket.

![index.html in the bucket](images/09-tf-s3-ls.png)

`terraform apply` attached a bucket policy that allows `s3:GetObject` to everyone on the bucket and its objects.

![Bucket policy](images/10-tf-bucket-policy.png)

### Lambda function and function URL

`terraform apply` created `LambdaFunction` (Python 3.11, handler `lambda.lambda_handler`) with the existing `LabRole`.

![terraform apply: Lambda](images/11-tf-lambda-apply.png)

After the apply, Terraform printed the `function_url` output.

![function_url output](images/12-tf-function-url.png)

The function URL shows the *Welcome to the sample website* page that the function reads from the bucket. It first returned 403 Forbidden until I added the second permission `lambda:InvokeFunction` (see Problems).

![Function URL in the browser](images/13-tf-function-url-browser.png)

### EC2 instance

Console view of `allow-port-3000`: inbound rule TCP 3000 from `0.0.0.0/0`.

![Security group port 3000](images/14-tf-security-group.png)

`terraform apply` created the instance `my_app` and printed `public_ip`.

![public_ip output](images/15-tf-public-ip.png)

The React app answers at `http://<public_ip>:3000` (*Your app is Live!*).

![React app](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. In the CloudFormation **Changeset preview** of the update, which resources were added, and was the first instance changed or replaced? How can you tell?

   **Answer:** `SecondSecurityGroup` and `SecondInstance` were added (Action: Add). The first `Instance` was marked Modify with Replacement set to Conditional, because its user data changed. It was not replaced: after the update it still had the same ID, `i-07ced2e21730ecffe`, and the `Instance` event showed `UPDATE_COMPLETE` with no new resource created. Only its public DNS name changed (from `ec2-54-84-103-190` to `ec2-3-92-65-61`), because the update restarted the instance.
2. To remove everything in Part 10.1 you deleted one stack. What is the advantage compared with deleting each resource in the console?

   **Answer:** One action removes both instances and both security groups, in the right order, so nothing is forgotten or left running and costing Learner Lab credit. Deleting by hand risks missing a resource, or deleting the security group before the instance that uses it.
3. Why did you run `terraform init` again before creating the Lambda function?

   **Answer:** The Lambda code uses a new provider, `archive` (the `archive_file` data source that zips `lambda.py`). `terraform init` downloads and installs the provider plugins the configuration needs, so it must run again whenever a new provider is added.
4. What is stored in `terraform.tfstate`, and why must it **not** be committed to Git?

   **Answer:** It stores Terraform's record of the infrastructure it manages: each resource's ID and all its attributes. It can contain sensitive values and account details, and it changes with every apply, so it should stay local and never go into Git.
5. The `aws_s3_bucket_acl` block has a `depends_on`. What would go wrong without it?

   **Answer:** Terraform could try to set the `public-read` ACL before the ownership controls and the public access block are in place. S3 would then reject the ACL (ACLs disabled or public access blocked), and the apply would fail. `depends_on` forces the right order.
6. Compare CloudFormation and Terraform: name one thing they have in common and one difference you noticed in this lab.

   **Answer:** Both are infrastructure as code: I describe the resources in text files and the tool creates, updates and deletes them together. The difference I noticed: CloudFormation runs inside AWS as a stack that I managed from the console with a YAML template, while Terraform runs on my own computer with commands (`init`, `plan`, `apply`, `destroy`), uses HCL, and keeps its own state file.

## Problems and how I solved them (optional)

1. **S3 bucket error.** The first `terraform apply` created the bucket but failed with `AccessDenied` for `s3:GetBucketObjectLockConfiguration` (explicit deny in a Learner Lab service control policy). Terraform reads this setting every time it refreshes the bucket. I pinned the AWS provider to `~> 5.0` (v5.100.0) and used `terraform apply -refresh=false` for the rest of the lab (also `terraform destroy -refresh=false`). The failed run left the bucket in the state without `tags_all`, which caused an update of the bucket that hit the same denied read, so I added an empty `tags_all` to the bucket in the state (backup kept) and applied again.
2. **Slow download.** Downloading the AWS provider timed out several times, so I downloaded it with a resumable `curl` and installed it in `~/.terraform.d/plugins`.
3. **Function URL returned 403 Forbidden.** I added a second `aws_lambda_permission` with `lambda:InvokeFunction`, as the lab suggests.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [ ] Stack `cf-lab-stack` deleted.
- [ ] `terraform destroy` finished with *Destroy complete*.

