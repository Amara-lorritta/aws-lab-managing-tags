## **Managing Resources with Tagging**

## **Overview**

In this lab, I learned how to manage AWS resources effectively using tags. Tags are metadata labels applied to AWS resources that help organize, automate, and control operations such as start, stop, and termination.
The lab was divided into two sections:

Task Section – Using the AWS CLI and provided scripts to find and modify EC2 instances based on tag values.

Challenge Section – Identifying and terminating EC2 instances missing required tags (to enforce compliance).

This hands-on lab demonstrated how to automate lifecycle management for Amazon EC2 instances using tagging, shell scripts, and AWS SDKs (PHP).


## **Objectives & Learning Outcomes**

After completing this lab, I successfully:

Applied and modified tags for AWS resources.

Queried EC2 instances using tag filters and JMESPath expressions in the AWS CLI.

Automated tagging and bulk updates with shell scripts.

Used a PHP script to start and stop EC2 instances based on tags.

Implemented a tag-or-terminate policy to maintain compliance.


## **Architecture**

<img width="1000" height="300" alt="0667332d-4e59-4cfd-bccc-bc8af8765c74" src="https://github.com/user-attachments/assets/5df5df49-989c-40b1-9026-cb7386543f32" />


The environment contained:

1 VPC named Lab VPC

1 Public subnet and 1 Private subnet

1 EC2 Linux instance (CommandHost) 

8 EC2 instances (mix of development, staging, and production environments)

Tags used:
Project: ERPSystem / Experiment1

Version: 1.0

Environment: development / staging / production
 

## **Commands & Steps**
```bash

# Step 1: Find all instances tagged as Project=ERPSystem
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem"

# Step 2: List instance IDs only
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].InstanceId'

# Step 3: Include instance ID and Availability Zone
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone}'

# Step 4: Include Project, Environment, and Version tags
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone,Project:Tags[?Key==`Project`] | [0].Value,Environment:Tags[?Key==`Environment`] | [0].Value,Version:Tags[?Key==`Version`] | [0].Value}'

# Step 5: Filter for Development instances only
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" "Name=tag:Environment,Values=development" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone,Project:Tags[?Key==`Project`] | [0].Value,Environment:Tags[?Key==`Environment`] | [0].Value,Version:Tags[?Key==`Version`] | [0].Value}'

# Step 6: Edit version tag for development instances
nano change-resource-tags.sh

# Script content
#!/bin/bash
ids=$(aws ec2 describe-instances \
--filter "Name=tag:Project,Values=ERPSystem" "Name=tag:Environment,Values=development" \
--query 'Reservations[*].Instances[*].InstanceId' --output text)
aws ec2 create-tags --resources $ids --tags 'Key=Version,Value=1.1'

# Run the script
./change-resource-tags.sh

# Step 7: Verify version tags were updated
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,Project:Tags[?Key==`Project`] |[0].Value,Environment:Tags[?Key==`Environment`] |[0].Value,Version:Tags[?Key==`Version`] |[0].Value}'

# Step 8: Navigate to aws-tools and run stopinator.php to stop development instances
cd aws-tools
./stopinator.php -t"Project=ERPSystem;Environment=development"

# Step 9: Restart instances
./stopinator.php -t"Project=ERPSystem;Environment=development" -s

# Step 10: (Challenge) Identify and terminate instances without Environment tag
nano terminate-instances.php

# Run the termination script
./terminate-instances.php -region <your-region> -subnetid <your-subnet-id>

```

## **Screenshots**

Output showing ERPSystem project instances filtered by tags.
<img width="1094" height="1015" alt="ERPSystem project" src="https://github.com/user-attachments/assets/189eedff-8e92-4c76-a2a2-eaacb9143537" />
 
The Bash script used to update Version tags.
<img width="1161" height="678" alt="change resource tag" src="https://github.com/user-attachments/assets/27ce22c8-afff-4454-83ab-77c4860a1292" />

Running stopinator.php to stop development instances.
<img width="1151" height="978" alt="stopinator PHP" src="https://github.com/user-attachments/assets/4d964355-bff0-49cc-b4dc-c302c2e18c59" />

EC2 Console showing instances in “stopped” state.
<img width="1797" height="454" alt="two instances stopped" src="https://github.com/user-attachments/assets/7d42b21a-7d00-456d-bbe8-7f3377323cbd" />

Script terminating non-compliant instances.
<img width="1678" height="352" alt="cli showing terminated  instances" src="https://github.com/user-attachments/assets/fb87e68b-9c3a-42b4-a654-b2ada5170b20" />


## **Tools Used**

Amazon EC2

Amazon VPC

AWS CLI

AWS SDK for PHP

JMESPath Queries

Nano Editor

Linux Bash Scripts

## **Key Takeaways**

Tagging helps organize and automate EC2 resource management.

JMESPath syntax allows precise and readable AWS CLI output.

Using scripts for batch operations minimizes manual effort.

Stopinator-style automation can reduce costs by scheduling non-production resource shutdowns.

Enforcing tag compliance improves security and governance.

## **What Actually Happened**

I connected to the CommandHost EC2 instance, queried all ERPSystem project instances, and filtered them based on tags. 

I modified the Version tag for all development instances using a Bash script. Then I tested automation with the stopinator.php tool to stop and restart development instances.

Finally, I executed the terminate-instances.php challenge script, which identified EC2 instances missing the Environment tag and automatically terminated them — ensuring all resources complied with the tagging policy.

## **Author**

Amarachi Emeziem
Cloud Engineer/Security - AWS Certified

LinkedIn Profile: https://www.linkedin.com/in/amarachilemeziem/

