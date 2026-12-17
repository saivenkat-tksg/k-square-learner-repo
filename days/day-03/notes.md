# Day 3 notes: what I did

## The big picture

I made a computer in AWS using code instead of clicking. Then I proved three things about it.

## Before the jobs: I built the server

- I made the VM ready: bigger disk, swap, and the tools.
- I copied the code to the VM.
- I ran `terraform init`, `plan` and `apply`.
- AWS then had a server and a door. The door lets only my laptop in.
- One problem on the way: the company blocked Mumbai, so I switched to Sydney.

## Job A: add a storage bucket

**Question from the client:** "Where will customers' claim photos go?"

- I wrote a small file, `storage.tf`, that describes a private storage bucket.
- The plan said "1 to add", so Terraform left the server alone and only added the bucket.
- **What it shows:** I can grow the setup by adding code.

## Job B: catch a hand change

**Question:** "What if someone changes it by hand?"

- I opened the door to the whole internet by hand, like a careless colleague.
- `terraform plan` spotted it and showed the extra rule. That difference is called drift.
- I ran `terraform apply` and the door closed again. The next plan said "No changes".
- **What it shows:** Terraform notices changes nobody wrote in the code.

## Job C: rebuild without me

**Question:** "Could my team rebuild this without you?"

- I deleted everything with `terraform destroy`.
- I downloaded a fresh copy of the code into a new folder, as a stranger would.
- I rebuilt it in about 49 seconds. A new server, door and bucket appeared.
- **What it shows:** anyone with my files can rebuild it. But data does not come back, because code is not a backup.

## Terraform commands I used

| Command | What it does |
|---|---|
| `terraform init` | Downloads the AWS plugin (once per folder) |
| `terraform plan` | Previews the changes, changes nothing |
| `terraform apply` | Makes the changes |
| `terraform destroy` | Deletes everything Terraform built |
| `terraform output` | Prints values such as `app_url` |
| `terraform state list` | Shows what Terraform remembers |