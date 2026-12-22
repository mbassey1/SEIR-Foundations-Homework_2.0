Rebuild the class Terraform lab from Week 8 
What Terraform did: 

`terraform init` downloaded the AWS provider plugin (and any referenced modules) because Terraform does not natively include cloud provider APIs—it needs these plugins to translate my configuration into real AWS API calls—and without initialization Terraform cannot communicate with AWS or read/write state. `terraform plan` told me which resources would be created, modified, or destroyed, along with the attribute differences for each resource, by comparing my configuration against the current state and generating an execution plan without making any actual changes to AWS. `aws_vpc.app1` is a resource address where `aws_vpc` is the resource type (an AWS VPC) and `app1` is the resource name I defined in my configuration; Terraform uses this address to map my configuration to the corresponding real object in state and to reference the resource elsewhere. My state currently lives in a remote backend in AWS since I transferred the local `terraform.tfstate` file to a S3 bucker, and I must not delete it because it records the binding between my AWS resources and my configuration—deleting it would make Terraform lose track of existing resources, so the next `apply` would attempt to recreate them and could cause conflicts or unexpected behavior. Something that went wrong in my prereq check was that I originally did not change all the resource names for the vpcs. Therefore, there were errors doing the first 'terraform apply'. 

**Mistakes I made:**



**Commands I now know by heart:**
terraform init 
terraform validate 
terraform plan 
terraform apply 
terraform destroy



**Remote state and the network:** 
In at least 5 sentences, explain:

Why the S3 bucket is built by a separate Terraform project (bootstrap_state/) instead of in class5/.
What terraform init -migrate-state moved, from where to where — and how head-object and exit code 0 proved it worked.
The difference between the Internet Gateway and the NAT gateway, and why the public and private route tables point at different ones.
Your answer to the Well-Architected question in 8.4: what happens to the private subnets in 1b and 1c if 1a goes down?
Why you destroyed the network at the end, and what you kept (and why).




21 Runs: 



