# Day 3 field report: ClaimDesk's server, built from code

Written for Ramesh Iyer's team at Meridian Mutual.

## 1. Summary for Ramesh

Yes, ClaimDesk's server can be rebuilt exactly from the files. I deleted everything, took a fresh copy of the code into a new folder, and Terraform (the tool that builds servers from code) built the server, the "door" (the firewall) and the storage bucket again in about 49 seconds. The app was ready a few minutes later.

Only one internet address, mine, is allowed through the door. I know this because the code says so, and `terraform plan` shows any difference between the code and the real setup. When I opened the door by hand, the plan found the extra rule straight away, and `terraform apply` closed it again.

One limit: the code rebuilds the setup, but not the data stored on the old server.

## 2. What I did

### Job A: a home for claim documents

- My "Plan: ..." line: `Plan: 1 to add, 0 to change, 0 to destroy.`
- Why it matters to Meridian: Customers will send photos of damage with their claims. A private storage bucket keeps them in a place that is separate from the server. If the server is replaced, its disk is lost, but the bucket and its files stay. The plan said "1 to add" because Terraform remembers that the server and door already exist, so it only added the bucket.

### Job B: somebody left the door open

- What `terraform plan` showed me: A `~` next to the door, a `-` in front of `0.0.0.0/0` (meaning "anyone on the internet"), and `Plan: 0 to add, 1 to change, 0 to destroy.` This difference between the code and the real setup is called drift.
- What I would ask before closing the door at a real client: Who opened it, and why? Is someone using it right now, for example for a live demo? Is any customer data exposed? If real customer data is exposed I would close it at once and tell the owner. Otherwise I would ask first, so I don't break something someone depends on.

### Job C: the handover test

- How long the rebuild took: `real 0m49.164s` for `terraform apply`. The app needed a few more minutes to start.
- What came back, and what did not: The server, the door and the bucket came back from code. Their addresses and the bucket name are new. Anything stored only on the old server, such as claims, did not come back. Code is not a backup of data.

## 3. One risk I see

The database runs on the same small server as the app. If the server is ever replaced, for example by a small change to a setting, all the claims in it are lost. This could be very bad, because claims are the client's core data. First I would check where the database lives and whether there are backups. I would also always read the plan for `must be replaced` before applying anything. Job D shows how a change from `dev` to `demo` would trigger exactly this.

## 4. How I used AI

- The most useful question I asked, and what I learned: "How does Terraform detect changes made by hand?" I learned that `terraform plan` reads the code, the saved state, and the real setup in AWS, and then compares them. Drift is any difference between them.
- One thing the AI told me that I checked in my own terminal, and what I found: The AI said that adding a bucket would make the plan say "1 to add", because the server and door already exist. I ran `terraform plan` and it said exactly `Plan: 1 to add, 0 to change, 0 to destroy.`

## 5. One problem I hit

When I ran `terraform plan`, it failed with an error: "not authorized to perform ec2:DescribeImages with an explicit deny in a service control policy", in the Mumbai region (`ap-south-1`). This means my organization has a rule that blocks that action in that region, and I cannot change such a rule myself. I tested with the AWS command line that the same lookup was allowed in Sydney (`ap-southeast-2`), changed the region in `main.tf` to Sydney, and the plan then worked (`Plan: 2 to add`). I also had to repeat the same region change in the fresh copy for Job C, because a change that is not saved in Git is not handed over.