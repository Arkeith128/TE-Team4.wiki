## Day 2 - Logs

### Terraform:

Terraform would be the direction we will go to spin up and configure our resources in AWS.

* Pros: 

  Our code for the most part would be our documentation for everything that we did

* Cons:

### Cloud Formation:

Should our Terraform plans fail Cloud Formation was to be the backup.

Cloud Formation as backup if Terraform fails. 

Terraform link shared by Chris: https://learn.hashicorp.com/tutorials/terraform/aws-build
Terraform issue: 
	IaM roles/permission would be a problem
	Statefile needs to be shared for all users to implement or sync resources in AWS
	
	The backup for Terraform would be Cloudformation 
	
Repository should be accessible to all members 

Tools to help build the infrastructure --> ??

Use (draw.io) to create a simple diagram of the use case

The team at the end tried Elastic Bean to set up the app server.

********************________________**************************

Created a key pair (needed to connect to instance using SSH)--> Download this key pair to be able to connect via SSH
	• Once you download the keypair, you will have to change the permission of the keypair
		○ Open terminal
		○ Locate key pair directory
		○ chmod 400 keypair-team.pem
Launch an application using Beanstalk
	• Chose t2 micro(free tier) and S3 bucket to save the template (AMI). 
	• Associated the instance with key pair, changed security group inbound rule and opened port 22 and port 8080 for SSH and Jenkins 

Connect to Ec2 using SSH:
	• Choose the Ec2( named project at this time) and click connect. 
	• Select SSH client. Copy the code from "Example" and paste it in the terminal 
