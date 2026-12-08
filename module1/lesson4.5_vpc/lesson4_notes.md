BAM 7.1 

Before you run it, work out the mask and AWS usable addresses for two of your subnets by hand. Did the script agree? If not, which one was wrong — you or the script — and why?

### BAM_7.1 — Checking my math with Python

Before I ran the script, I worked out two of my subnets by hand so I could
compare. I picked public-a and private2-c because they're at opposite ends of
my addressing plan.

**Subnet 1: 10.196.1.0/24 (public-a)**

A /24 means 24 bits are the network and 32 - 24 = 8 bits are left for hosts.

Mask in binary (8 bits per octet):
  11111111 . 11111111 . 11111111 . 00000000

Using the weights 128 64 32 16 8 4 2 1:
  11111111 = 128+64+32+16+8+4+2+1 = 255
  00000000 = 0
So the mask is 255.255.255.0.

Total addresses = 2^8 = 256.

AWS keeps 5 addresses in every subnet:
  .0   = network address
  .1   = VPC router
  .2   = DNS
  .3   = future use
  .255 = broadcast
So AWS usable = 256 - 5 = 251, and the range is 10.196.1.4 - 10.196.1.254.

**Subnet 2: 10.196.23.0/24 (private2-c)**

Same /24 prefix, so the mask is the same: 255.255.255.0.
Total = 2^8 = 256.
Reserved: .0, .1, .2, .3, .255.
AWS usable = 256 - 5 = 251, range 10.196.23.4 - 10.196.23.254.

**Did the script agree?**

Yes. When I ran check_my_vpc.py it printed 256 total and 251 AWS usable for
both subnets, with the same usable ranges I got by hand, so my arithmetic was
right. I also learned why the number is 251 and not the 254 we learned in the
video: AWS takes 5 addresses, not just the network and broadcast ones.

**Breaking it on purpose**

I changed private1-b from 10.196.12.0/24 to 10.196.11.0/24 so it would collide
with private1-a, and re-ran the script. It printed:

  PLAN FAILED:
    - private1-a 10.196.11.0/24 OVERLAPS private1-b 10.196.11.0/24


**BAM 7.2: Jira Items Table** 
| Key | Type | Summary | Story points |
|---|---|---|---|
| SNM-32 | Epic | Build us-east-1 VPC (10.196.0.0/16) | — |
| SNM-33 | Story | As the public tier, I need 3 public subnets in 3 AZs so internet-facing web servers survive an AZ outage | 3 |
| SNM-34 | Story | As the application tier, I need 3 private subnets in 3 AZs so the app has no direct internet exposure and survives an AZ outage | 3 |
| SNM-35 | Story | As the data tier, I need 3 private subnets in 3 AZs so databases stay isolated and survive an AZ outage | 3 |
| SNM-36 | Task | [Shared] VPC balerica-vpc — 10.196.0.0/16 — us-east-1 | 2 |
| SNM-37 | Task | [Shared] Internet Gateway balerica-igw | 1 |
| SNM-38 | Task | [Public] Route table balerica-public-rt | 2 |
| SNM-39 | Task | [Private] Route table balerica-private-rt | 2 |
| SNM-40 | Task | [Public] Subnet balerica-public-a — 10.196.1.0/24 — us-east-1a | 1 |
| SNM-41 | Task | [Public] Subnet balerica-public-b — 10.196.2.0/24 — us-east-1b | 1 |
| SNM-42 | Task | [Public] Subnet balerica-public-c — 10.196.3.0/24 — us-east-1c | 1 |
| SNM-43 | Task | [Private1] Subnet balerica-private1-a — 10.196.11.0/24 — us-east-1a | 1 |
| SNM-44 | Task | [Private1] Subnet balerica-private1-b — 10.196.12.0/24 — us-east-1b | 1 |
| SNM-45 | Task | [Private1] Subnet balerica-private1-c — 10.196.13.0/24 — us-east-1c | 1 |
| SNM-46 | Task | [Private2] Subnet balerica-private2-a — 10.196.21.0/24 — us-east-1a | 1 |
| SNM-47 | Task | [Private2] Subnet balerica-private2-b — 10.196.22.0/24 — us-east-1b | 1 |
| SNM-48 | Task | [Private2] Subnet balerica-private2-c — 10.196.23.0/24 — us-east-1c | 1 |
| SNM-49 | Task | CR: Build us-east-1 VPC 10.196.0.0/16 | 2 |
| SNM-50 | Task | Teardown: no lab VPCs left in my AWS account | 1 |

**Space name:** `SEIR-Net_MJBass` — **Key:** `SNM`


**BAM 7.3 Questions**
CR key: SNM-49

Reviewer's name: John Walker, Jr. 

The reviewer's question, and how you answered it (2–3 sentences): John wrote to me "make sure you verify it’s been deleted in AWS and maybe take a screenshot of it and save it as proof." I told him I already made a plan to tear down my VPC when finished with it in AWS and agreed to take the screenshot when done. 

Classmate's name: John Walker, Jr. 

Classmate's CR key: SNJW-37

Question I asked my classmate: "Hey John, make sure to test one of your private IPs in your browser before you launch the website. This will ensure your subnets were configured correctly." 



**BAM 7.4 Questions**

Anything in my plan that turned out to be wrong or missing when you actually built it: The route tables were originally wrong. Even after doing the explicit associations for the private subnets, separate route tables for each subnet appeared to have been created. Therefore I had to go back and delete them individually. 

My VPC ID: vpc-0c8b0fe823773fb77

How you deleted it, and in what order: I deleted the gateways first and then the VPC. 

If AWS refused to delete something, what did it say, and what did you delete first?: I tried deleting excess route tables but AWS said it already had an explicit association so could not be deleted. I had to go back and confirm what it was connected to and found out I had created an additional private subnet when I'd already had one. I went back and connected all of my private subnets to that route table instead.

**BAM 7.6 Questions:**
Question 1: Open one subnet task the script created. If you did BAM_7.2, compare it to the one you typed. Which is more accurate, and why?

I opened the public-a — 10.196.1.0/24 subnet task, and its description lists the mask, total addresses, AWS-usable count, usable range, and public-IP flag. The script's version is more accurate because it computes those values directly from the CIDR with Python's ipaddress module instead of relying on hand arithmetic, and it derives the public/private flag from the subnet name consistently across all nine subnets. My hand-typed version in BAM_7.2 was more prone to off-by-one and copy-paste errors, so the generated ticket is the more reliable one.

Question 2: The script doesn't know your AZs or story points. Where in the code would you add AZs? (Name the function.)

I would add AZs in the build_items function, since that is where each task's summary and description are constructed. I would pass an AZ mapping into build_items, then inject the matching AZ into the subnet task description in place of the current "Pick the AZ from my network_architecture file" placeholder. The function would become <build_items(region, vpc_cidr, subnets, az_map=None)>. Story points would be added separately in the create method's fields dict, but AZs belong in build_items because they are written into the description there.

Question 3: Why does the script save vpc-jira-import.json after every ticket, not once at the end?

Saving after every ticket makes the file a crash-safe record, so if the run dies partway through, it still shows exactly which keys were created and how far the import got. It also keeps the run-once guard in place from the very first write, since the file is saved before the Epic is created and therefore blocks a duplicate import even after a mid-run failure. A save-only-at-the-end design would lose that record on any interruption and would allow the same plan to be imported twice.

**Evidence tables for instances:**

| Run   | Date | Time zone| AZ | Public Subnet | Private IPv4 | VPC ID | Instance ID | PublicIPv4 | DNS | Screenshot | Terminated? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| 1     | DATE   | PDT     | us-east-1a | subnet-0d5c219ef3f9e0ab3  | 10.196.1.113 | vpc-0e5e6f571d4206b45 |  i-001e9258ad2b4978c | 44.192.109.124 | ec2-44-192-109-124.compute-1.amazonaws.com | - | Yes  |
| 2    |  Date   | PDT     | us-east-1b| subnet-01595c836a39c47a2  |10.196.2.231  | vpc-0e5e6f571d4206b45  |  i-0b01e0c7e43c70b7a     |  44.202.9.73  | ec2-44-202-9-73.compute-1.amazonaws.com  |  -   | Yes  |
| 3     | Date | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com | -   | Yes  |
| 4     | Date | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com | -   | Yes  |
| 5     | Date | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com | -   | Yes  |
| 6     | Date | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com | -   | Yes  |
| 7     | Date | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com | -   | Yes  |