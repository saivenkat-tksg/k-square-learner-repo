# Day 3 – Field Report: Building ClaimDesk's Server from Code

Written for Ramesh Iyer's team at Meridian Mutual.

## 1. Summary for Ramesh

I built ClaimDesk's server infrastructure in AWS using Terraform instead of creating everything manually through the AWS Console.

I first prepared a virtual machine, installed the required tools, copied the Terraform code, and used `terraform init`, `terraform plan`, and `terraform apply` to create the infrastructure.

I then tested three important things: adding storage for customer claim photos, detecting manual changes to the firewall, and rebuilding the entire infrastructure using a fresh copy of the code.

The rebuild took approximately 49 seconds. This proved that the infrastructure can be recreated using the code without depending on the person who originally created it.

One limitation I identified is that Terraform can rebuild the infrastructure, but it cannot automatically recover application data that was stored only on the old server.

## 2. What I did

### Before the jobs: Building the server

- I prepared the virtual machine by increasing its disk size, configuring swap memory, and installing the required tools.
- I copied the Terraform project files to the virtual machine.
- I ran `terraform init` to download the required AWS provider.
- I ran `terraform plan` to preview the infrastructure changes.
- I ran `terraform apply` to create the infrastructure in AWS.
- AWS created the server and its security group (firewall). The firewall allowed access only from my laptop's public IP address.

**One problem I faced:** The company organization policy blocked the EC2 image lookup in the Mumbai region (`ap-south-1`). I verified that the same lookup worked in Sydney (`ap-southeast-2`), changed the AWS region in `main.tf`, and continued with the deployment.

### Job A: Adding storage for claim documents

**Question from the client:** "Where will customers' claim photos go?"

- I created a new Terraform file called `storage.tf`.
- I used it to define a private AWS S3 storage bucket.
- I ran `terraform plan` to check what Terraform would create.
- The plan showed `1 to add`, which meant Terraform would create only the new bucket without changing the existing server or firewall.

**Why it matters to Meridian:** Customers may upload photos and documents when submitting insurance claims. Keeping these files in a separate storage bucket means they are not dependent on the server's disk. Even if the server is replaced, the stored documents can remain available in the bucket.

**What it shows:** I can expand existing infrastructure by adding new resources through code without unnecessarily changing existing resources.

### Job B: Detecting a manual firewall change

**Question:** "What happens if someone changes the firewall manually in AWS?"

- I manually changed the security group in AWS and opened access to the entire internet using `0.0.0.0/0`.
- I ran `terraform plan` to check whether Terraform could identify the manual change.
- Terraform detected the difference between the configuration in the code and the actual AWS setup. This difference is called **drift**.
- The plan showed an additional firewall rule that was not present in the Terraform configuration.
- I ran `terraform apply` to bring the firewall back to the configuration defined in the code.
- I ran `terraform plan` again, and it showed `No changes`.

**Why it matters to Meridian:** A manually opened firewall can expose company infrastructure to unwanted internet access. Terraform helps identify these unexpected changes and restore the intended security configuration.

**What it shows:** Terraform can detect manual infrastructure changes and help bring the actual AWS environment back in line with the code.

### Job C: Rebuilding the infrastructure without me

**Question:** "Could another team member rebuild this infrastructure without depending on you?"

- I first deleted the existing infrastructure using `terraform destroy`.
- I downloaded a fresh copy of the Terraform code into a new folder.
- I used the fresh copy to initialize Terraform and create the infrastructure again.
- I ran `terraform apply` to rebuild the resources.
- The rebuild took approximately 49 seconds.
- AWS created a new server, security group, and storage bucket.

**What came back:**

- The EC2 server.
- The security group (firewall).
- The S3 storage bucket.

**What did not come back:**

- Data stored only on the old server.
- Application data that was not separately backed up.
- The original resource addresses and generated values, which could be different after recreation.

**Why it matters to Meridian:** The team does not need to depend on one person to create the infrastructure. Anyone with the correct Terraform files, permissions, and configuration can rebuild the environment.

However, infrastructure code is not a data backup. Customer claim records and important documents need a separate backup and recovery strategy.

## 3. One risk I see

The main risk is losing customer claim data when the server is destroyed or replaced.

Terraform can recreate the server, firewall, and storage resources, but it cannot automatically recover data that existed only on the old server.

For an insurance company like Meridian Mutual, losing claim records could seriously affect business operations and customer service.

Before applying infrastructure changes, I would:

- Check whether the application database is stored on the server or in a separate managed database.
- Verify that regular database backups are available.
- Check whether customer documents are stored separately in S3.
- Review the Terraform plan carefully, especially resources marked `must be replaced`.
- Confirm that a recovery process has been tested before making major infrastructure changes.

## 4. How I used AI

- **The most useful question I asked:** "How does Terraform detect changes made manually in AWS?"

  I learned that Terraform compares the configuration files, its saved state, and the actual infrastructure in AWS to identify differences. These unexpected differences are called drift.

- **One thing the AI suggested that I verified in my terminal:** Adding a new S3 bucket should create only that resource if the existing server and firewall are already managed by Terraform.

  I created `storage.tf`, ran `terraform plan`, and verified that it showed `Plan: 1 to add, 0 to change, 0 to destroy.`

- I also verified that Terraform could rebuild the infrastructure using a fresh copy of the project instead of relying on my original working folder.

## 5. One problem I hit

When I initially ran `terraform plan`, AWS returned an authorization error:

```text
not authorized to perform ec2:DescribeImages with an explicit deny in a service control policy
```

The error occurred in the Mumbai region (`ap-south-1`).

This meant that my organization's Service Control Policy (SCP) explicitly blocked the EC2 image lookup. I could not change this organization-level restriction myself.

To investigate, I used the AWS CLI to test the same image lookup in the Sydney region (`ap-southeast-2`). The lookup was allowed there.

I changed the AWS region in `main.tf` to Sydney and ran Terraform again. The plan worked and showed `Plan: 2 to add`.

I also repeated the region change in the fresh copy used for Job C because changes made locally but not saved in Git are not automatically included when another person downloads the project.

## 6. Terraform commands I used

| Command | Purpose |
|---|---|
| `terraform init` | Downloads the required Terraform providers and initializes the working folder. |
| `terraform plan` | Previews the infrastructure changes without applying them. |
| `terraform apply` | Creates or updates the infrastructure in AWS. |
| `terraform destroy` | Deletes the infrastructure managed by Terraform. |
| `terraform output` | Displays output values such as the application URL. |
| `terraform state list` | Lists the resources Terraform currently tracks in its state file. |

**Overall learning:** I learned how to create AWS infrastructure using Terraform, add resources without disturbing existing infrastructure, detect manual changes, and rebuild an environment using a fresh copy of the code. Most importantly, I understood that infrastructure can be recreated from code, but customer data requires a separate backup and recovery strategy.