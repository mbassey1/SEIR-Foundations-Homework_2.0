**Evidence tables for instances:**

| Run   | Date | Time zone| AZ | Public Subnet | Public Host IP | VPC ID | Instance ID | PublicIPv4 | DNS | Screenshot | Terminated? |
|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| 1     | 11.29.2026   | PDT     | us-east-1a | subnet-0d5c219ef3f9e0ab3  | 10.196.1.113 | vpc-0e5e6f571d4206b45 |  i-001e9258ad2b4978c | 44.192.109.124 | ec2-44-192-109-124.compute-1.amazonaws.com | [public_subnet_a.jpg](screenshots/public_subnet_a.jpg)  | Yes  |
| 2    | 11.29.2026   | PDT     | us-east-1b| subnet-01595c836a39c47a2  |10.196.2.231  | vpc-0e5e6f571d4206b45  |  i-0b01e0c7e43c70b7a     |  44.202.9.73  | ec2-44-202-9-73.compute-1.amazonaws.com  | [public_subnet_b.jpg](screenshots/public_subnet_b.jpg)    | Yes  |
| 3     |11.29.2026   | PDT     | us-east-1c | subnet-0d159ff5122329d10| 10.196.3.139   |vpc-0e5e6f571d4206b45 | i-0688e73d1e43396de | 3.81.224.91 |   ec2-3-81-224-91.compute-1.amazonaws.com |[public_subnet_c.jpg](screenshots/public_subnet_c.jpg)  | Yes  |

**Evidence tables for activities**

|Activity | Comments |
|----------|----------|
|Binary Game High Score|11675|
|Theo Quiz First-Try Score and Question That Took the Longest|My first try score was 15 out of 20. The question that took the longest was 14 because it required the most work shown.|
|VPC CIDR and Region| 10.196.0.0/16; us-east-1|
|Hardest part of the design| The hardest part of the design was remembering all of the configurations when creating VPCs in AWS. This is because if i forget to enable SSH in my ports, the instance will not run. This expanded my learning by letting me know that it is very difficult to operate an EC2 instance if my SSH port is not running.|

