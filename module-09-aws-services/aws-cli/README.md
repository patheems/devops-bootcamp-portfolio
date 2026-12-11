# Interacting with AWS CLI

Until now I clicked everything together in the AWS console. In this demo I did the same things from the terminal: I created a security group, a key pair, an EC2 instance and IAM resources with the AWS CLI, and then I queried what I had made.

## Install and configure the AWS CLI

I installed AWS CLI v2 on my Mac and ran `aws configure` with the access key of my IAM user. I used `eu-central-1` (Frankfurt) as the default region, the same region as my other EC2 instance, and `json` as the output format. `aws configure` writes the region and output format to `~/.aws/config` and the keys to `~/.aws/credentials`. Both files live outside any Git repo.

![aws --version showing aws-cli 2.43.5, aws configure with region eu-central-1 and output json, and the config and credentials files with the keys blurred](img/aws-cli-version-and-configuration-iam-user.png)

## Create an EC2 instance with a security group

First I created a security group `my-sg` in the default VPC with `aws ec2 create-security-group`. Then I opened port 22 only for my own IP (a `/32` CIDR), the same restriction I used for my manually created instance. `describe-security-groups` confirms the inbound SSH rule and the default allow-all outbound rule:

```bash
aws ec2 create-security-group --group-name my-sg --description "My SG" --vpc-id <vpc-id>
aws ec2 authorize-security-group-ingress \
  --group-id sg-053f5435006667ded \
  --protocol tcp --port 22 --cidr <my-ip>/32
```

![authorize-security-group-ingress for port 22 from my IP, and describe-security-groups showing the inbound and outbound rules of my-sg](img/aws-cli-create-security-group.png)

With the security group and the key pair (see the next section) in place, I launched one `t3.micro` instance from an Amazon Linux 2023 AMI with `run-instances`:

```bash
aws ec2 run-instances \
  --image-id ami-0b8f866ce42a761ef \
  --count 1 \
  --instance-type t3.micro \
  --key-name MyKpCli \
  --security-group-ids sg-053f5435006667ded \
  --subnet-id subnet-0a29bad0509d2f3f0
```

![run-instances output: the new instance with security group my-sg and private IP 172.31.7.132](img/aws-cli-create-instances.png)

## Create an SSH key pair

`create-key-pair` returns the private key only once, in its JSON output. With `--query 'KeyMaterial' --output text` I wrote just the key to a `.pem` file, outside this repo:

```bash
aws ec2 create-key-pair \
  --key-name MyKpCli \
  --query 'KeyMaterial' \
  --output text > MyKpCli.pem
```

![create-key-pair saving the key material to MyKpCli.pem](img/aws-cli-create-key-pair.png)

My first SSH attempt failed with `Too many authentication failures`. My SSH agent offered its other keys first, and the server disconnected after the maximum number of attempts before it reached `MyKpCli.pem`. `-o IdentitiesOnly=yes` makes SSH use only the key I pass with `-i`, and with that I could log in:

```bash
chmod 400 MyKpCli.pem
ssh -o IdentitiesOnly=yes -i MyKpCli.pem ec2-user@<public-ip>
```

![SSH login with MyKpCli.pem into the new Amazon Linux 2023 instance at private IP 172.31.7.132](img/aws-cli-ssh-into-new-instance.png)

## Create IAM user, group and policy

I created a group `MyGroupCli` and a user `MyUserCli`, and added the user to the group. `get-group` shows the membership, and `list-users` shows the new user next to my existing IAM user:

```bash
aws iam create-group --group-name MyGroupCli
aws iam create-user --user-name MyUserCli
aws iam add-user-to-group --user-name MyUserCli --group-name MyGroupCli
aws iam get-group --group-name MyGroupCli
aws iam list-users
```

![create-group, create-user, add-user-to-group, get-group and list-users for MyGroupCli and MyUserCli](img/aws-cli-create-user-and-group.png)

Permissions go on the group, not on the user, so every user I add to `MyGroupCli` gets them. I looked up the ARN of the AWS managed policy `AmazonEC2FullAccess` with a `--query` filter on `list-policies`, attached it to the group, and checked the result:

```bash
aws iam list-policies --query 'Policies[?PolicyName==`AmazonEC2FullAccess`].Arn' --output text
aws iam attach-group-policy --group-name MyGroupCli --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
aws iam list-attached-group-policies --group-name MyGroupCli
```

![list-policies returning the AmazonEC2FullAccess ARN, attach-group-policy, and list-attached-group-policies showing the policy on MyGroupCli](img/aws-cli-iam-policies.png)

## List and browse AWS resources

`describe-instances` returns a lot of JSON. `--filters` narrows down which resources come back, and `--query` (JMESPath) picks the fields. Here I listed the IDs of all `t3.micro` instances. A typo in the filter value (`t3.mmicro`) doesn't give an error, just an empty list, which is good to know when a script suddenly finds nothing. With the right value, it lists both instances: my manually created one and the one I created from the CLI.

```bash
aws ec2 describe-instances \
  --filters "Name=instance-type,Values=t3.micro" \
  --query "Reservations[].Instances[].InstanceId"
```

![describe-instances with an instance-type filter and a query: an empty list for the typo, then two instance IDs](img/aws-cli-describe-instances-with-filter.png)
