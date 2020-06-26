Reference: https://www.youtube.com/watch?v=sIx7MO4rcCU

0. Ensure to check VPC, Network ACLs, Subnets, etc
  - in case of doing this from the AWS provided by LinuxAcademy, the Security Group had an inbound rule only set its source to the VPC, add the rule to set its source also to 0.0.0.0/0

1. Download version 2
https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

2. I used Mac so I used this link for a reference: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-mac.html

once done with downloading it then check if AWS CLI is installed:

$ which aws
$ aws --version

3. add credentials

$ aws configure --profile **USERNAME**
AWS Access Key ID [None]: ...CNYUY2X
AWS Secret Access Key [None]: .....WXewfnqa2b

Default region name [None]: us-east-1

Default output format [None]: json

Check if it is added at:
~/.aws/config

4. add a key pair for EC2

$ aws ec2 create-key-pair --key-name MyKeyPair --query 'KeyMaterial' --output text > MyKeyPair.pem

Verify if the key pair is added:

$ aws ec2 describe-key-pairs

5. add a security group

Create a security group for a specific VPC:

$ aws ec2 create-security-group --group-name my-sg --description "My security group" --vpc-id vpc-1a....

Verify if there is already a security group:

$ aws ec2 describe-key-pairs

6. add a rule to the security group

To allow inbound SSH connection:
$ aws ec2 authorize-security-group-ingress --group-id **groupID** --protocol tcp --port 22 --cidr **Public IP of the AWS from http://checkip.amazonaws.com**/32

7. Create an EC2 instance
7.1 search for an AMI ID, available from the AWS launch EC2 page
7.2 Search for the Security group: available from groupID value $ aws ec2 describe-security-groups
7.3 search for the subnet ID, from VPC, Your VPS, Subnets, also available from SubnetID from $ aws ec2 describe-subnets

7.4 run the instance

$ aws ec2 run-instances --image-id ** AMI ID ** --count ** # of instances ## --instance-type ** AMI instance type** --key-name **Available from Key Pair, Key Pair Name** --security-group-ids **sg-########** --subnet-id **subnet ID** 

8. SSH into the image
chmod 400 **Key pair** 
ssh -i ** per key ** ec2-user@** Public IP address**

9. delete the key pair:
$ aws ec2 delete-key-pair --key-name ** PEM key **

10. delete the EC2 instance
$ aws ec2 terminate-instances --instace-id ** Instance ID **

11. delete the security group (After deleting the instance)
$ aws ec2 delete-security-group --group-id **sg-#####** 