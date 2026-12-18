# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Sopheap Sothiphak
- **Student ID:** e20221038
- **Learner Lab user name:** voclabs/user5623366=SOPHEAP_SOTHIPHAK
- **Bucket name:** my-bucket-707274434562
- **Date completed:** 18 December 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded three files one at a time: `02-free-trial.png`, a `.txt` file and a `.pdf` file. The function created the folders `png/`, `txt/` and `pdf/` and moved each file into the folder named after its extension. The bucket root was empty afterwards.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

The log stream shows one run per upload (08:09:57, 08:10:50 and 08:11:54 UTC). The output grew from `We have 1 png file(s).` to include `txt`, then `pdf`, so the function counted the files in each type folder correctly.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **From Upload to the log line.**
   1. I upload a file in the S3 console; S3 stores it in the bucket as a new object (a PUT event).
   2. The S3 event notification (the trigger) matches the PUT event and invokes the Lambda function `educative-lambda-function`, passing the bucket name and object key in the event.
   3. Lambda starts the function using its execution role `LabRole` (checked by IAM).
   4. The function calls S3 to copy the object into `<type>/<name>` and delete the original, then lists the bucket and counts the files per folder.
   5. `print` output is sent by Lambda to Amazon CloudWatch Logs, where it appears in the function's log group as `We have N <type> file(s).`

2. **Why PUT only.** The function writes into the same bucket that triggers it. An upload is a PUT event, while the function's `copy_object` is a Copy event. Limited to PUT, the function's own copy does not trigger it again. With **All object create events**, every copy would invoke the function again; here the second run tries to copy the object onto itself, which S3 refuses, so it fails and Lambda retries. With code that writes a new key each time, it would loop endlessly and cost money.

3. **Permissions `LabRole` needs.** (1) Access to S3 to read, copy, list and delete objects in the bucket (`s3:GetObject`, `s3:PutObject`, `s3:ListBucket`, `s3:DeleteObject`). (2) Permission to write logs to CloudWatch Logs (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`).

4. **Who runs the code.** AWS runs it: Lambda provisions and manages the servers, starts an execution environment when the trigger fires, and shuts it down afterwards. I pay only for the compute used: the number of requests and the execution time (duration x memory), not for idle servers. S3 storage and CloudWatch log storage are charged separately.

## Problems and how I solved them (optional)

- The console layout is newer than the lab text: the execution role is chosen with the **Custom execution role** toggle under *Additional settings*. I turned it on and selected `LabRole`.
- The Permissions page showed an `iam:GetPolicy` access-denied error. This is the expected "insufficient privileges" message in the Learner Lab and did not affect the function.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
