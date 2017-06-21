# Setting up the Security Group

This script relies upon your knowledge of your own VPC.  In normal setups, your VPC consists of several security groups.  In order for this script to work, ensure that you have a security group that has one ingress route that allows ALL TRAFFIC from your IP address.  It should look something like this:

[[images/security_group_example.png]]

(Note that that is not an actual IP address and you must replace it with your own)

Once the security group is created, copy down the security **Group ID** because you'll need it later.

# Authentication and Security

It is **HIGHLY RECOMMENDED** that you use an IAM user specifically created for the purpose of update this security group.  While it is easier up-front to simply assign your root AWS API keys, these can easily be stolen as they are stored in clear text on your computer.

[Creating an IAM user](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console) is not in the scope of this documentation.  However, for ease, feel free to use the policy below that will provide the necessary privileges needed:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1497987342000",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeSecurityGroups"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1497987374000",
            "Effect": "Allow",
            "Action": [
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupIngress"
            ],
            "Resource": [
                "arn:aws:ec2:us-east-1:accn:security-group/sg-xxxxxxxx"
            ]
        }
    ]
}
```

Update the resource to reflect the necessary values on your AWS instance.

# Adding the new credentials to your AWS CLI Profile

[AWS provides extensive documentation](http://docs.aws.amazon.com/cli/latest/userguide/cli-multiple-profiles.html) on creating a new named profile for your IAM user.

# Testing your access

To test your credentials, use the AWS CLI to execute the following command:

    aws ec2 describe-security-groups

If you get output, congratulations, you are ready to go!