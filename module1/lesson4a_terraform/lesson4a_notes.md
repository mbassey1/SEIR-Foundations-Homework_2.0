Rebuild the class Terraform lab from Week 8 
What Terraform did: 

`terraform init` downloaded the AWS provider plugin (and any referenced modules) because Terraform does not natively include cloud provider APIs—it needs these plugins to translate my configuration into real AWS API calls—and without initialization Terraform cannot communicate with AWS or read/write state. `terraform plan` told me which resources would be created, modified, or destroyed, along with the attribute differences for each resource, by comparing my configuration against the current state and generating an execution plan without making any actual changes to AWS. `aws_vpc.app1` is a resource address where `aws_vpc` is the resource type (an AWS VPC) and `app1` is the resource name I defined in my configuration; Terraform uses this address to map my configuration to the corresponding real object in state and to reference the resource elsewhere. My state currently lives in a remote backend in AWS since I transferred the local `terraform.tfstate` file to a S3 bucker, and I must not delete it because it records the binding between my AWS resources and my configuration—deleting it would make Terraform lose track of existing resources, so the next `apply` would attempt to recreate them and could cause conflicts or unexpected behavior. Something that went wrong in my prereq check was that I originally did not change all the resource names for the vpcs. Therefore, there were errors doing the first 'terraform apply'. 

**Mistakes I made:**
- Didn't rename appvpc to run# the first time. 
- Tried to edit my dependency files before tearing down my current infrastructure. I accidentally did terraform apply and it deleted/replaced some of my resources and kept others. 


**Commands I now know by heart:**
terraform init 
terraform validate 
terraform plan 
terraform apply 
terraform destroy



**Remote state and the network:** 
In at least 5 sentences, explain:

The S3 bucket lives in a separate bootstrap_state/ project because Terraform parses the backend block during init, before any resources are created, so a bucket defined in class5/ couldn't be referenced by class5/'s own backend—the bootstrap project creates it with local state first, breaking the chicken-and-egg loop. terraform init -migrate-state then moved the state file from local terraform.tfstate into that S3 bucket, and aws s3api head-object returning exit code 0 proved the object now physically exists there (a missing object would return 404 and non-zero). The Internet Gateway is the VPC's direct bidirectional door to the internet, while the NAT Gateway is a one-way outbound proxy sitting in a public subnet with an Elastic IP; that's why the public route table points at the IGW and the private route table points at the NAT. In the 8.4 Well-Architected scenario, an outage in AZ 1a does not physically affect the private subnets in 1b and 1c, but survival depends on having pre-provisioned enough capacity in those remaining AZs rather than relying on auto-scaling during a degraded event—static stability. Finally, I destroyed the network to stop hourly NAT Gateway and Elastic IP charges, but kept the S3 state bucket because it holds the durable record of everything Terraform managed, costs essentially nothing, and deleting it would lose the mapping between configuration and any remaining resources.




21 Runs: 

Runs 1-3 took 30 minutes because I had to rerun the tfplan file because I accidentally deployed without changing the names. A resource's address—type plus name—is its identity in Terraform's state. The state file keys each real AWS object under its address, so aws_vpc.app1 and aws_vpc.run01 are two different identities even though they point at the same block of configuration. When you rename the block, Terraform looks for aws_vpc.run01 in state, finds nothing, and plans to create it; it then sees aws_vpc.app1 in state with no matching configuration and plans to destroy it. The result is a destroy-and-recreate of a VPC that already existed in AWS. The fix is terraform state mv aws_vpc.app1 aws_vpc.run01 (or a moved block in newer Terraform) so the existing object is re-keyed to the new address instead of being replaced.

