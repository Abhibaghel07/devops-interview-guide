# AWS for DevOps - Labs and Practice

These labs are designed to be **Free Tier friendly**, but "free" depends on your account age, your Free Tier plan and current AWS pricing. Always read the **Cost note** in each lab.

## Rules for every lab

1. **Lab 1 first.** Do not start any other lab until your budget alert exists.
2. Use one Region for all labs (for example `eu-central-1` or `us-east-1`). Billing alarms must be in `us-east-1`.
3. Tag everything you create with `Project=aws-labs`. This makes cleanup easy with **Resource Groups and Tag Editor**.
4. Do the **Cleanup** section the same day.
5. Use **AWS CloudShell** if you do not want to install the CLI locally.
6. Use small instance types: `t3.micro` or `t2.micro` (check which one is Free Tier eligible in your Region), and `db.t4g.micro` or `db.t3.micro` for RDS.

Set variables once in your shell (CloudShell or local):

```bash
export AWS_REGION=eu-central-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo $ACCOUNT_ID
```

## Lab list

| # | Lab | Main services | Cost risk |
|---|-----|---------------|-----------|
| 1 | Billing alarm and IAM admin user with MFA | Budgets, CloudWatch, IAM | None |
| 2 | IAM role for EC2 (no access keys) | IAM, EC2, S3 | Very low |
| 3 | Custom VPC with public and private subnets | VPC | Low (NAT is optional and paid) |
| 4 | EC2 web server with user data | EC2 | Low |
| 5 | ALB + Auto Scaling Group | ELB, ASG | Medium (ALB hourly) |
| 6 | S3 static website + versioning + lifecycle | S3 | Very low |
| 7 | CloudWatch alarm with SNS email | CloudWatch, SNS | Very low |
| 8 | RDS in a private subnet | RDS | Medium - delete quickly |
| 9 | Lambda + API Gateway hello world | Lambda, API Gateway | Very low |
| 10 | CloudTrail investigation | CloudTrail | Very low |
| 11 | Secrets Manager and Parameter Store from EC2 | SSM, Secrets Manager | Low |
| 12 | CloudFormation stack and drift detection | CloudFormation | Very low |

---

## Lab 1: Billing alarm and IAM admin user with MFA

**Goal:** Protect your account before doing anything else: a budget alert, a CloudWatch billing alarm, MFA on root, and a daily-use admin identity with MFA.

**Cost note:** Free. The first two AWS Budgets are free; a few CloudWatch alarms are within the Free Tier.

**Steps:**

1. Sign in as root. Go to **Security credentials** and **assign an MFA device** to the root user (passkey, security key or authenticator app).
2. **Billing and Cost Management -> Billing preferences:** enable **Receive Free Tier usage alerts** and **Receive CloudWatch billing alerts**.
3. **Billing and Cost Management -> Budgets -> Create budget -> Use a template -> Monthly cost budget**. Set the amount to 5 USD and enter your email. (Or use a "Zero spend budget" to be alerted on any spend.)
4. Create the admin identity. Recommended: **IAM Identity Center** (enable it, create a user, create a permission set `AdministratorAccess`, assign it to your account). Simpler alternative for a single learning account: an **IAM user**:
   ```bash
   aws iam create-group --group-name Admins
   aws iam attach-group-policy --group-name Admins \
     --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   aws iam create-user --user-name lab-admin
   aws iam add-user-to-group --user-name lab-admin --group-name Admins
   aws iam create-login-profile --user-name lab-admin \
     --password 'Use-A-Strong-Unique-Password-1!' --password-reset-required
   ```
5. Sign in as `lab-admin` using the account sign-in URL (`https://<account-id>.signin.aws.amazon.com/console`). Go to **IAM -> Users -> lab-admin -> Security credentials -> Assign MFA device**.
6. Create a CloudWatch billing alarm (must be in `us-east-1`):
   ```bash
   aws sns create-topic --name billing-alerts --region us-east-1
   aws sns subscribe --region us-east-1 \
     --topic-arn arn:aws:sns:us-east-1:$ACCOUNT_ID:billing-alerts \
     --protocol email --notification-endpoint you@example.com
   aws cloudwatch put-metric-alarm --region us-east-1 --alarm-name billing-over-5usd \
     --namespace AWS/Billing --metric-name EstimatedCharges \
     --dimensions Name=Currency,Value=USD --statistic Maximum --period 21600 \
     --evaluation-periods 1 --threshold 5 --comparison-operator GreaterThanThreshold \
     --alarm-actions arn:aws:sns:us-east-1:$ACCOUNT_ID:billing-alerts
   ```
7. Confirm the SNS subscription from your email inbox.
8. From now on, sign out of root and use only `lab-admin` (or your Identity Center user).

**Expected result:** A budget exists, the billing alarm shows `OK` or `INSUFFICIENT_DATA` (billing metrics can take hours to appear), root and admin both have MFA.

**Cleanup:** Keep everything from this lab. It protects you for all other labs.

**Break it and fix it:**
- Try to create the billing alarm in `eu-central-1`. The metric has no data there. Fix: billing metrics live only in `us-east-1`.
- Forget to confirm the SNS email subscription; trigger a test with `aws cloudwatch set-alarm-state --alarm-name billing-over-5usd --state-value ALARM --state-reason test --region us-east-1`. No email arrives. Fix: confirm the subscription (status must not be `PendingConfirmation`).

---

## Lab 2: IAM role for EC2 (no access keys)

**Goal:** Let an EC2 instance read from S3 using an IAM role, and prove that no access keys are stored on the server.

**Cost note:** One `t3.micro`/`t2.micro` for less than an hour - normally covered by Free Tier. A public IPv4 address is charged per hour (very small amount).

**Steps:**

1. Create a bucket and a test file:
   ```bash
   BUCKET=aws-labs-$ACCOUNT_ID-role
   aws s3 mb s3://$BUCKET
   echo "hello from s3" > hello.txt && aws s3 cp hello.txt s3://$BUCKET/
   ```
2. Create the trust policy file `trust-ec2.json`:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Service": "ec2.amazonaws.com" },
       "Action": "sts:AssumeRole"
     }]
   }
   ```
3. Create a least-privilege permissions policy `s3-read-one-bucket.json` (replace the bucket name):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": "s3:ListBucket",
         "Resource": "arn:aws:s3:::aws-labs-111122223333-role" },
       { "Effect": "Allow", "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::aws-labs-111122223333-role/*" }
     ]
   }
   ```
4. Create the role, attach policies, create the instance profile:
   ```bash
   aws iam create-role --role-name lab-ec2-s3-read --assume-role-policy-document file://trust-ec2.json
   aws iam put-role-policy --role-name lab-ec2-s3-read --policy-name s3-read \
     --policy-document file://s3-read-one-bucket.json
   aws iam attach-role-policy --role-name lab-ec2-s3-read \
     --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
   aws iam create-instance-profile --instance-profile-name lab-ec2-s3-read
   aws iam add-role-to-instance-profile --instance-profile-name lab-ec2-s3-read \
     --role-name lab-ec2-s3-read
   ```
5. Launch an Amazon Linux 2023 instance in the default VPC with this instance profile (console: **EC2 -> Launch instance -> Advanced details -> IAM instance profile**). No key pair is needed - we will use Session Manager.
6. Wait about 2 minutes, then **EC2 -> Instance -> Connect -> Session Manager -> Connect**. Run:
   ```bash
   aws sts get-caller-identity          # shows assumed-role/lab-ec2-s3-read/i-...
   aws s3 ls s3://aws-labs-<account-id>-role/
   aws s3 cp s3://aws-labs-<account-id>-role/hello.txt -
   ls ~/.aws 2>/dev/null || echo "no credentials file - good"
   aws s3 ls                            # AccessDenied: we did not allow ListAllMyBuckets
   ```

**Expected result:** The instance reads the file. There is no `~/.aws/credentials` file. Listing all buckets is denied (least privilege works).

**Cleanup:**
```bash
aws ec2 terminate-instances --instance-ids <instance-id>
aws s3 rb s3://$BUCKET --force
aws iam remove-role-from-instance-profile --instance-profile-name lab-ec2-s3-read --role-name lab-ec2-s3-read
aws iam delete-instance-profile --instance-profile-name lab-ec2-s3-read
aws iam delete-role-policy --role-name lab-ec2-s3-read --policy-name s3-read
aws iam detach-role-policy --role-name lab-ec2-s3-read --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name lab-ec2-s3-read
```

**Break it and fix it:**
- Remove the `/*` from the `s3:GetObject` resource. Reading the file now fails with AccessDenied. Fix: object actions need `bucket/*`; bucket actions like `ListBucket` need the bucket ARN.
- Detach `AmazonSSMManagedInstanceCore`, reboot the instance. Session Manager can no longer connect. Fix: re-attach it - SSM needs this permission to register the instance.

---

## Lab 3: Custom VPC with public and private subnets

**Goal:** Build a two-AZ VPC: two public subnets, two private subnets, an Internet Gateway, route tables, and (optionally) a NAT Gateway.

**Cost note:** VPC, subnets, route tables and IGW are free. **A NAT Gateway is NOT free** (hourly + per GB, roughly a few US cents per hour - check current pricing). Create it only for the test, then delete it and release the Elastic IP within the hour.

**Steps (CLI; the console "VPC and more" wizard is a good alternative):**

```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc},{Key=Project,Value=aws-labs}]' \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

AZ1=$(aws ec2 describe-availability-zones --query "AvailabilityZones[0].ZoneName" --output text)
AZ2=$(aws ec2 describe-availability-zones --query "AvailabilityZones[1].ZoneName" --output text)

PUB1=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24  --availability-zone $AZ1 --query Subnet.SubnetId --output text)
PUB2=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24  --availability-zone $AZ2 --query Subnet.SubnetId --output text)
PRIV1=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.11.0/24 --availability-zone $AZ1 --query Subnet.SubnetId --output text)
PRIV2=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.12.0/24 --availability-zone $AZ2 --query Subnet.SubnetId --output text)
aws ec2 modify-subnet-attribute --subnet-id $PUB1 --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB2 --map-public-ip-on-launch

IGW_ID=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB1
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB2

PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV1
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV2
echo "VPC=$VPC_ID PUB1=$PUB1 PUB2=$PUB2 PRIV1=$PRIV1 PRIV2=$PRIV2 IGW=$IGW_ID PUB_RT=$PUB_RT PRIV_RT=$PRIV_RT"
```

Optional NAT test (paid - delete quickly):
```bash
EIP=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT=$(aws ec2 create-nat-gateway --subnet-id $PUB1 --allocation-id $EIP --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT
aws ec2 create-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT
```

Then launch one instance in `PRIV1` with the Lab 2 style SSM role, connect with Session Manager (works only with NAT or SSM VPC endpoints), and run `curl -I https://aws.amazon.com`.

**Expected result:** In the VPC console **Resource map**, public subnets point to the IGW, private subnets point to the NAT (or to nothing). Private instance has no public IP but can reach the internet through NAT.

**Cleanup (order matters):**
```bash
# terminate any instances first, then:
aws ec2 delete-nat-gateway --nat-gateway-id $NAT
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT
aws ec2 release-address --allocation-id $EIP
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
for s in $PUB1 $PUB2 $PRIV1 $PRIV2; do aws ec2 delete-subnet --subnet-id $s; done
aws ec2 delete-route-table --route-table-id $PUB_RT
aws ec2 delete-route-table --route-table-id $PRIV_RT
aws ec2 delete-vpc --vpc-id $VPC_ID
```
If you want to reuse this VPC in Labs 4, 5 and 8, keep it but **delete the NAT Gateway and release the Elastic IP now**.

**Break it and fix it:**
- Delete the `0.0.0.0/0` route in the private route table. `curl` from the private instance hangs. Fix: add the NAT route back.
- Put the NAT Gateway in a **private** subnet. Private instances still cannot reach the internet. Fix: NAT must be in a public subnet whose route table points to the IGW.
- Create a custom NACL for `PRIV1` that allows only outbound 443. `curl` times out. Fix: also allow inbound ephemeral ports 1024-65535 (NACLs are stateless).

---

## Lab 4: EC2 web server with user data

**Goal:** Launch a web server that installs and configures itself on first boot using user data.

**Cost note:** One Free Tier eligible instance for less than an hour, plus a small public IPv4 charge. Terminate it at the end.

**Steps:**

1. Create a security group in the default VPC (or `lab-vpc` from Lab 3) allowing HTTP from anywhere:
   ```bash
   VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)
   SG_WEB=$(aws ec2 create-security-group --group-name lab-web-sg --description "lab web" \
     --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG_WEB --protocol tcp --port 80 --cidr 0.0.0.0/0
   ```
2. Create `userdata.sh`:
   ```bash
   #!/bin/bash
   dnf install -y nginx
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
   AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
   ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
   echo "<h1>Hello from $ID in $AZ</h1>" > /usr/share/nginx/html/index.html
   echo "ok" > /usr/share/nginx/html/health
   systemctl enable --now nginx
   ```
3. Launch the instance with IMDSv2 required:
   ```bash
   AMI=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --query Parameter.Value --output text)
   INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
     --security-group-ids $SG_WEB --user-data file://userdata.sh \
     --metadata-options HttpTokens=required \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab-web},{Key=Project,Value=aws-labs}]' \
     --query "Instances[0].InstanceId" --output text)
   aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID
   PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
     --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
   curl http://$PUBLIC_IP/
   ```
   (Use `t2.micro` if `t3.micro` is not Free Tier eligible in your Region.)

**Expected result:** `curl` returns `Hello from i-... in <az>`. Opening the IP in a browser shows the same page.

**Cleanup:**
```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_WEB      # keep it if you continue with Lab 5
```

**Break it and fix it:**
- Remove the port 80 rule. `curl` times out (not "refused"). Fix: re-add the rule. Lesson: timeout usually means a firewall/network block.
- Break user data (for example type `dnf install -y nginxx`). The page does not load. Debug with Session Manager or `aws ec2 get-console-output`, and read `/var/log/cloud-init-output.log`. Fix the script and launch a new instance (user data runs only on first boot).
- Stop and start the instance. The public IP changes. Fix: use an Elastic IP or, better, a load balancer + DNS.

---

## Lab 5: ALB + Auto Scaling Group

**Goal:** Build a highly available, self-healing web tier: ALB in two AZs, ASG with a launch template, target tracking scaling.

**Cost note:** An ALB is charged per hour plus capacity units (Free Tier may include some ALB hours for eligible accounts - check). Two small instances. Do the lab in one sitting (about 1 hour) and delete everything.

**Steps:**

1. Security groups (default VPC or `lab-vpc`):
   ```bash
   SG_ALB=$(aws ec2 create-security-group --group-name lab-alb-sg --description "alb" --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG_ALB --protocol tcp --port 80 --cidr 0.0.0.0/0
   SG_APP=$(aws ec2 create-security-group --group-name lab-app-sg --description "app" --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG_APP --protocol tcp --port 80 --source-group $SG_ALB
   ```
2. Launch template using the Lab 4 user data:
   ```bash
   aws ec2 create-launch-template --launch-template-name lab-web-lt --launch-template-data "{
     \"ImageId\":\"$AMI\",\"InstanceType\":\"t3.micro\",
     \"SecurityGroupIds\":[\"$SG_APP\"],
     \"MetadataOptions\":{\"HttpTokens\":\"required\"},
     \"UserData\":\"$(base64 -w0 userdata.sh)\"}"
   ```
3. Pick two subnets in different AZs (public subnets if instances need internet for `dnf` and you have no NAT):
   ```bash
   SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
     --query "Subnets[0:2].SubnetId" --output text)
   SUBNET_A=$(echo $SUBNETS | cut -d' ' -f1); SUBNET_B=$(echo $SUBNETS | cut -d' ' -f2)
   ```
4. ALB, target group, listener:
   ```bash
   TG_ARN=$(aws elbv2 create-target-group --name lab-web-tg --protocol HTTP --port 80 --vpc-id $VPC_ID \
     --health-check-path /health --query "TargetGroups[0].TargetGroupArn" --output text)
   ALB_ARN=$(aws elbv2 create-load-balancer --name lab-web-alb --subnets $SUBNET_A $SUBNET_B \
     --security-groups $SG_ALB --query "LoadBalancers[0].LoadBalancerArn" --output text)
   aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
     --default-actions Type=forward,TargetGroupArn=$TG_ARN
   ```
5. Auto Scaling Group with ELB health checks and target tracking:
   ```bash
   aws autoscaling create-auto-scaling-group --auto-scaling-group-name lab-web-asg \
     --launch-template LaunchTemplateName=lab-web-lt,Version='$Latest' \
     --min-size 2 --max-size 4 --desired-capacity 2 \
     --vpc-zone-identifier "$SUBNET_A,$SUBNET_B" --target-group-arns $TG_ARN \
     --health-check-type ELB --health-check-grace-period 120
   aws autoscaling put-scaling-policy --auto-scaling-group-name lab-web-asg --policy-name cpu50 \
     --policy-type TargetTrackingScaling \
     --target-tracking-configuration '{"PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},"TargetValue":50.0}'
   ```
6. Test:
   ```bash
   ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN --query "LoadBalancers[0].DNSName" --output text)
   for i in $(seq 1 6); do curl -s http://$ALB_DNS/; echo; done
   ```
7. Self-healing test: terminate one instance in the console and watch the ASG **Activity** tab launch a replacement.

**Expected result:** Responses alternate between two instance IDs in two AZs. A terminated instance is replaced automatically within a few minutes.

**Cleanup:**
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name lab-web-asg --force-delete
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
sleep 60
aws elbv2 delete-target-group --target-group-arn $TG_ARN
aws ec2 delete-launch-template --launch-template-name lab-web-lt
# wait until instances are terminated, then:
aws ec2 delete-security-group --group-id $SG_APP
aws ec2 delete-security-group --group-id $SG_ALB
```

**Break it and fix it:**
- Change the health check path to `/healthz` (does not exist). Targets become unhealthy; the ALB fails open or returns 503 if no target was ever healthy, and the ASG keeps replacing instances. Fix: correct the path.
- Remove the `SG_APP` rule that allows the ALB SG. Targets go unhealthy (health checks time out), users get 503/504. Fix: allow port 80 from the ALB security group.
- Stop nginx on one instance (via Session Manager: `sudo systemctl stop nginx`). Watch it become unhealthy and get replaced.

---

## Lab 6: S3 static website + versioning + lifecycle

**Goal:** Host a static website on S3, enable versioning to recover from mistakes, and add a lifecycle rule.

**Cost note:** A few KB of storage and requests - effectively free. (Production sites should use CloudFront with OAC and keep the bucket private; this lab uses S3 website hosting for learning.)

**Steps:**

1. Create the bucket and files:
   ```bash
   SITE=aws-labs-site-$ACCOUNT_ID
   aws s3 mb s3://$SITE
   echo '<h1>Version 1</h1>' > index.html
   echo '<h1>Not found</h1>' > error.html
   ```
2. Enable versioning and website hosting:
   ```bash
   aws s3api put-bucket-versioning --bucket $SITE --versioning-configuration Status=Enabled
   aws s3 website s3://$SITE --index-document index.html --error-document error.html
   ```
3. Allow public read **for this bucket only** (turn off Block Public Access at bucket level - keep it on at account level unless you must change it):
   ```bash
   aws s3api put-public-access-block --bucket $SITE --public-access-block-configuration \
     BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
   cat > site-policy.json <<EOF
   {"Version":"2012-10-17","Statement":[{"Sid":"PublicRead","Effect":"Allow","Principal":"*",
     "Action":"s3:GetObject","Resource":"arn:aws:s3:::$SITE/*"}]}
   EOF
   aws s3api put-bucket-policy --bucket $SITE --policy file://site-policy.json
   aws s3 cp index.html s3://$SITE/ && aws s3 cp error.html s3://$SITE/
   curl http://$SITE.s3-website.$AWS_REGION.amazonaws.com/
   ```
   (Some older Regions use `s3-website-<region>` with a dash; the console shows the exact URL under **Properties -> Static website hosting**.)
4. Overwrite and recover:
   ```bash
   echo '<h1>Version 2 - broken</h1>' > index.html && aws s3 cp index.html s3://$SITE/
   aws s3api list-object-versions --bucket $SITE --prefix index.html \
     --query "Versions[].[VersionId,IsLatest,LastModified]" --output table
   aws s3api copy-object --bucket $SITE --key index.html \
     --copy-source "$SITE/index.html?versionId=<OLD_VERSION_ID>"
   ```
5. Delete and undelete:
   ```bash
   aws s3 rm s3://$SITE/index.html                      # creates a delete marker
   aws s3api list-object-versions --bucket $SITE --prefix index.html --query "DeleteMarkers"
   aws s3api delete-object --bucket $SITE --key index.html --version-id <DELETE_MARKER_ID>
   ```
6. Lifecycle rule for old versions and incomplete uploads:
   ```bash
   cat > lc.json <<'EOF'
   {"Rules":[{"ID":"cleanup","Filter":{},"Status":"Enabled",
     "NoncurrentVersionTransitions":[{"NoncurrentDays":30,"StorageClass":"STANDARD_IA"}],
     "NoncurrentVersionExpiration":{"NoncurrentDays":90},
     "AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}
   EOF
   aws s3api put-bucket-lifecycle-configuration --bucket $SITE --lifecycle-configuration file://lc.json
   ```

**Expected result:** The website URL shows your page. You can restore an old version and undo a delete. The lifecycle rule appears in the **Management** tab.

**Cleanup:** A versioned bucket must be emptied of ALL versions and delete markers first. Easiest: console -> bucket -> **Empty** -> type "permanently delete" -> then **Delete bucket**. Or:
```bash
aws s3api delete-objects --bucket $SITE --delete "$(aws s3api list-object-versions --bucket $SITE \
  --query '{Objects: [Versions,DeleteMarkers][][].{Key:Key,VersionId:VersionId}}' --output json)"
aws s3 rb s3://$SITE
```

**Break it and fix it:**
- Turn Block Public Access fully on again. The site returns 403. Fix: BPA overrides public bucket policies - for a public site, use CloudFront + OAC instead of making the bucket public.
- Remove `/*` from the policy resource. The site returns 403. Fix: `s3:GetObject` needs object ARNs (`bucket/*`).

---

## Lab 7: CloudWatch alarm with SNS email

**Goal:** Get an email when an EC2 instance has high CPU, and see the alarm states change.

**Cost note:** A few alarms and an SNS email topic are within Free Tier. One small instance for 30 minutes.

**Steps:**

1. Create a topic and subscribe your email (confirm the email):
   ```bash
   TOPIC=$(aws sns create-topic --name lab-ops-alerts --query TopicArn --output text)
   aws sns subscribe --topic-arn $TOPIC --protocol email --notification-endpoint you@example.com
   ```
2. Launch an instance (Lab 4) and note `INSTANCE_ID`. Enable detailed monitoring for 1-minute metrics (small extra cost) or keep 5-minute periods.
3. Create the alarm:
   ```bash
   aws cloudwatch put-metric-alarm --alarm-name lab-high-cpu \
     --namespace AWS/EC2 --metric-name CPUUtilization --statistic Average \
     --dimensions Name=InstanceId,Value=$INSTANCE_ID --period 60 --evaluation-periods 2 \
     --threshold 70 --comparison-operator GreaterThanThreshold \
     --alarm-actions $TOPIC --ok-actions $TOPIC
   ```
4. Generate CPU load on the instance (Session Manager):
   ```bash
   sudo dnf install -y stress-ng
   stress-ng --cpu 2 --timeout 600s
   ```
5. Watch the alarm in **CloudWatch -> Alarms**. You can also test without load:
   ```bash
   aws cloudwatch set-alarm-state --alarm-name lab-high-cpu --state-value ALARM --state-reason "manual test"
   ```
6. Bonus: install the CloudWatch agent to collect memory and disk metrics, which EC2 does not send by default.

**Expected result:** Alarm goes OK -> ALARM; you receive an email. After stress ends, it goes back to OK and you receive an OK email.

**Cleanup:**
```bash
aws cloudwatch delete-alarms --alarm-names lab-high-cpu
aws sns delete-topic --topic-arn $TOPIC
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
```

**Break it and fix it:**
- Use dimension `InstanceId` with a wrong ID. Alarm stays `INSUFFICIENT_DATA`. Fix: dimensions must match exactly; check with `aws cloudwatch list-metrics --namespace AWS/EC2`.
- Try to alarm on memory. No metric exists. Fix: install and configure the CloudWatch agent (`CWAgent` namespace).

---

## Lab 8: RDS in a private subnet

**Goal:** Create a PostgreSQL database that is NOT reachable from the internet, and connect to it from an EC2 instance in the same VPC.

**Cost note:** **Higher risk lab.** Free Tier (if your account has it) covers a single-AZ `db.t4g.micro` or `db.t3.micro` with 20 GB for a limited time. **Multi-AZ, larger classes, and storage beyond the Free Tier cost money.** Disable automated backups for the lab or delete them, and **delete the database the same day**. Do not create a final snapshot unless you want to pay for its storage.

**Steps:**

1. Use `lab-vpc` from Lab 3 (two private subnets in two AZs) or the default VPC.
2. Security groups: `lab-app-sg` (for the EC2 client) and `lab-db-sg` allowing 5432 only from `lab-app-sg`. Make sure `VPC_ID`, `PRIV1` and `PRIV2` point to `lab-vpc` from Lab 3:
   ```bash
   SG_APP=$(aws ec2 create-security-group --group-name lab-app-sg --description "app" --vpc-id $VPC_ID --query GroupId --output text)
   SG_DB=$(aws ec2 create-security-group --group-name lab-db-sg --description "db" --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG_DB --protocol tcp --port 5432 --source-group $SG_APP
   ```
3. DB subnet group (two subnets, two AZs):
   ```bash
   aws rds create-db-subnet-group --db-subnet-group-name lab-db-subnets \
     --db-subnet-group-description "lab" --subnet-ids $PRIV1 $PRIV2
   ```
4. Create the database (password stored in Secrets Manager by RDS):
   ```bash
   aws rds create-db-instance --db-instance-identifier lab-db --engine postgres \
     --db-instance-class db.t4g.micro --allocated-storage 20 --storage-type gp3 \
     --master-username labadmin --manage-master-user-password \
     --db-subnet-group-name lab-db-subnets --vpc-security-group-ids $SG_DB \
     --no-publicly-accessible --no-multi-az --backup-retention-period 0
   aws rds wait db-instance-available --db-instance-identifier lab-db
   aws rds describe-db-instances --db-instance-identifier lab-db \
     --query "DBInstances[0].[Endpoint.Address,MasterUserSecret.SecretArn]"
   ```
5. Launch an EC2 instance in the same VPC with `SG_APP` and an SSM role (it needs SSM connectivity - public subnet with public IP, or NAT/endpoints). Connect with Session Manager:
   ```bash
   sudo dnf install -y postgresql16
   psql "host=<endpoint> port=5432 user=labadmin dbname=postgres sslmode=require"
   ```
   Get the password from Secrets Manager (console, or `aws secretsmanager get-secret-value` if the instance role allows it).
6. From your laptop, try `nc -vz <endpoint> 5432`. It fails (private DNS / no public access).

**Expected result:** The EC2 client connects; the internet cannot. The RDS console shows "Publicly accessible: No".

**Cleanup:**
```bash
aws rds delete-db-instance --db-instance-identifier lab-db --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier lab-db
aws rds delete-db-subnet-group --db-subnet-group-name lab-db-subnets
aws ec2 delete-security-group --group-id $SG_DB
# terminate the EC2 client; the RDS-managed secret is removed with the DB
```

**Break it and fix it:**
- Remove the SG rule for 5432. `psql` hangs (timeout). Fix: allow 5432 from the app SG (not from `0.0.0.0/0`).
- Create a subnet group with subnets in only one AZ. RDS rejects it. Fix: a DB subnet group needs subnets in at least two AZs (even for single-AZ DBs).

---

## Lab 9: Lambda + API Gateway hello world

**Goal:** Create a serverless HTTP endpoint: API Gateway HTTP API calling a Python Lambda function.

**Cost note:** Lambda and API Gateway have generous free usage for small tests. Effectively free.

**Steps:**

1. Create the execution role:
   ```bash
   cat > trust-lambda.json <<'EOF'
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}
   EOF
   aws iam create-role --role-name lab-lambda-role --assume-role-policy-document file://trust-lambda.json
   aws iam attach-role-policy --role-name lab-lambda-role \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
   ```
2. Write and package the function:
   ```bash
   cat > lambda_function.py <<'EOF'
   import json, os
   def lambda_handler(event, context):
       name = (event.get("queryStringParameters") or {}).get("name", "world")
       return {"statusCode": 200,
               "headers": {"Content-Type": "application/json"},
               "body": json.dumps({"message": f"hello {name}", "region": os.environ["AWS_REGION"]})}
   EOF
   zip function.zip lambda_function.py
   sleep 10   # give IAM time to propagate the new role
   aws lambda create-function --function-name lab-hello --runtime python3.13 \
     --role arn:aws:iam::$ACCOUNT_ID:role/lab-lambda-role \
     --handler lambda_function.lambda_handler --zip-file fileb://function.zip
   ```
   (Use any currently supported Python runtime listed in the Lambda console.)
3. Create an HTTP API with "quick create" and allow it to invoke the function:
   ```bash
   API_ID=$(aws apigatewayv2 create-api --name lab-hello-api --protocol-type HTTP \
     --target arn:aws:lambda:$AWS_REGION:$ACCOUNT_ID:function:lab-hello --query ApiId --output text)
   aws lambda add-permission --function-name lab-hello --statement-id apigw-invoke \
     --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
     --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT_ID:$API_ID/*"
   curl "https://$API_ID.execute-api.$AWS_REGION.amazonaws.com/?name=devops"
   ```
4. Look at logs: **CloudWatch -> Log groups -> /aws/lambda/lab-hello**, or `aws logs tail /aws/lambda/lab-hello --follow`.

**Expected result:** `{"message": "hello devops", "region": "..."}`. Logs show START/END/REPORT lines with duration and memory used.

**Cleanup:**
```bash
aws apigatewayv2 delete-api --api-id $API_ID
aws lambda delete-function --function-name lab-hello
aws logs delete-log-group --log-group-name /aws/lambda/lab-hello
aws iam detach-role-policy --role-name lab-lambda-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name lab-lambda-role
```

**Break it and fix it:**
- Remove the `add-permission` statement (`aws lambda remove-permission --function-name lab-hello --statement-id apigw-invoke`). The API returns 500 / "Internal Server Error". Fix: the Lambda resource policy must allow API Gateway to invoke it.
- Return a plain string instead of a dict with `statusCode`. With payload format 2.0 it may still work, but an ALB target would return 502. Lesson: integrations expect a specific response format.
- Set the timeout to 1 second and add `time.sleep(3)`. The call fails with a timeout in logs. Fix: increase the timeout or make the code faster.

---

## Lab 10: CloudTrail investigation

**Goal:** Find out who did something in your account, using CloudTrail Event history and a trail.

**Cost note:** Event history (90 days of management events) is free. The first copy of management events delivered to S3 by one trail is free; you pay only for S3 storage (tiny). Data events cost extra - do not enable them in this lab.

**Steps:**

1. Create a "suspicious" action: create and delete a security group, and try something you are not allowed to do:
   ```bash
   SG_TMP=$(aws ec2 create-security-group --group-name lab-suspicious --description test --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG_TMP --protocol tcp --port 22 --cidr 0.0.0.0/0
   aws ec2 delete-security-group --group-id $SG_TMP
   ```
2. Wait about 5 minutes (CloudTrail delivery is not instant). Search Event history:
   ```bash
   aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
     --max-results 5 --query "Events[].[EventTime,Username,EventName]" --output table
   aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
     --max-results 1 --query "Events[0].CloudTrailEvent" --output text | python3 -m json.tool
   ```
   Read `userIdentity.arn`, `sourceIPAddress`, `userAgent`, `requestParameters`.
3. Create a multi-Region trail to S3 for long-term storage (console: **CloudTrail -> Create trail**, enable **log file validation**, new S3 bucket). Then look at the delivered `.json.gz` files in the bucket after about 15 minutes.
4. Find failed calls in the console: **Event history -> filter "Error code"** or with **CloudTrail Lake** (paid - only read about it).
5. Investigation questions to answer:
   - Who opened port 22 to the world, from which IP, at what time?
   - Which tool did they use (console, CLI, SDK)?

**Expected result:** You can show the exact event with user, time, IP and parameters.

**Cleanup:**
```bash
aws cloudtrail delete-trail --name <your-trail-name>
aws s3 rb s3://<your-trail-bucket> --force
```
(In a real account, you would keep an organization trail forever.)

**Break it and fix it:**
- Search for `GetObject` events in Event history. You find nothing. Fix: S3 object-level actions are **data events**, which are not logged by default; enable them on a trail for specific buckets (paid).
- Look for events in a different Region from where you made the change. Not found. Fix: Event history is per Region (global services like IAM appear in `us-east-1`).

---

## Lab 11: Secrets Manager and Parameter Store from EC2

**Goal:** Store configuration and a secret, and read them from an EC2 instance using its role - no secrets in code or user data.

**Cost note:** Parameter Store standard parameters are free. Secrets Manager charges a small monthly fee per secret (pro-rated, and new secrets may have a free trial period) - delete the secret after the lab. Deleting has a 7-30 day recovery window; use `--force-delete-without-recovery` for the lab.

**Steps:**

1. Create a parameter and a secret:
   ```bash
   aws ssm put-parameter --name /lab/app/log_level --type String --value INFO
   aws ssm put-parameter --name /lab/app/api_key --type SecureString --value 'demo-api-key'
   aws secretsmanager create-secret --name lab/app/db --secret-string '{"username":"app","password":"demo-pass"}'
   ```
2. Create a role for EC2 (as in Lab 2) with SSM core access plus this inline policy:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": ["ssm:GetParameter", "ssm:GetParametersByPath"],
         "Resource": "arn:aws:ssm:*:*:parameter/lab/app/*" },
       { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
         "Resource": "arn:aws:secretsmanager:*:*:secret:lab/app/db-*" }
     ]
   }
   ```
   (`SecureString` with the default `aws/ssm` key works without extra KMS permissions in the same account. A customer managed key would need `kms:Decrypt`.)
3. On the instance (Session Manager):
   ```bash
   aws ssm get-parameters-by-path --path /lab/app --with-decryption --query "Parameters[].[Name,Value]" --output table
   aws secretsmanager get-secret-value --secret-id lab/app/db --query SecretString --output text
   ```

**Expected result:** Values are read with temporary role credentials. Trying `--path /` (outside `/lab/app`) returns nothing or AccessDenied.

**Cleanup:**
```bash
aws ssm delete-parameters --names /lab/app/log_level /lab/app/api_key
aws secretsmanager delete-secret --secret-id lab/app/db --force-delete-without-recovery
# terminate the instance and delete the role/instance profile as in Lab 2
```

**Break it and fix it:**
- Change the secret resource ARN to `secret:lab/app/db` (no `-*`). Access is denied. Fix: Secrets Manager adds a 6-character random suffix to secret ARNs; use `-*` or the full ARN.
- Encrypt the parameter with a customer managed KMS key without giving the role `kms:Decrypt`. Reading with decryption fails. Fix: allow `kms:Decrypt` on that key (key policy + IAM).

---

## Lab 12: CloudFormation stack and drift detection

**Goal:** Create resources with code, change them by hand, detect the drift, and update safely with a change set.

**Cost note:** CloudFormation is free for AWS resource types; the S3 bucket and SG cost nothing.

**Steps:**

1. Save as `lab-stack.yaml`:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: Lab stack - bucket and security group
   Parameters:
     VpcId:
       Type: AWS::EC2::VPC::Id
   Resources:
     LabBucket:
       Type: AWS::S3::Bucket
       Properties:
         VersioningConfiguration:
           Status: Enabled
         Tags:
           - Key: Project
             Value: aws-labs
     WebSG:
       Type: AWS::EC2::SecurityGroup
       Properties:
         GroupDescription: Web from anywhere on 443
         VpcId: !Ref VpcId
         SecurityGroupIngress:
           - IpProtocol: tcp
             FromPort: 443
             ToPort: 443
             CidrIp: 0.0.0.0/0
   Outputs:
     BucketName:
       Value: !Ref LabBucket
     SecurityGroupId:
       Value: !GetAtt WebSG.GroupId
   ```
2. Deploy:
   ```bash
   aws cloudformation deploy --template-file lab-stack.yaml --stack-name lab-stack \
     --parameter-overrides VpcId=$VPC_ID
   aws cloudformation describe-stacks --stack-name lab-stack --query "Stacks[0].Outputs"
   ```
3. Create drift: in the EC2 console, add an inbound rule for port 22 to the stack's security group.
4. Detect drift:
   ```bash
   DRIFT_ID=$(aws cloudformation detect-stack-drift --stack-name lab-stack --query StackDriftDetectionId --output text)
   sleep 20
   aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id $DRIFT_ID
   aws cloudformation describe-stack-resource-drifts --stack-name lab-stack \
     --stack-resource-drift-status-filters MODIFIED
   ```
5. Change the template (add port 80) and preview with a change set:
   ```bash
   aws cloudformation deploy --template-file lab-stack.yaml --stack-name lab-stack \
     --parameter-overrides VpcId=$VPC_ID --no-execute-changeset
   aws cloudformation list-change-sets --stack-name lab-stack
   # review in the console, then execute the change set
   ```

**Expected result:** Drift status `DRIFTED` showing the extra port 22 rule. The change set shows `Modify` on `WebSG` before you apply it.

**Cleanup:**
```bash
aws s3 rm s3://<BucketName> --recursive   # bucket must be empty (all versions) to delete
aws cloudformation delete-stack --stack-name lab-stack
aws cloudformation wait stack-delete-complete --stack-name lab-stack
```
If deletion fails because the versioned bucket is not empty, empty it in the console and delete the stack again.

**Break it and fix it:**
- Put an invalid property (for example `CidrIp: 0.0.0.0/33`). The stack fails and rolls back. Read **Events** to find the error. Fix the template and redeploy.
- Delete the bucket by hand, then update the stack. CloudFormation may fail because the resource it manages is gone. Lesson: do not change IaC-managed resources manually.

---

## Final cleanup checklist (run after all labs)

- [ ] **EC2:** no running instances, no unattached volumes, no snapshots you do not need, no AMIs you created, no Elastic IPs.
- [ ] **VPC:** no NAT Gateways (state `deleted`), no interface endpoints, no extra VPCs.
- [ ] **ELB:** no load balancers or target groups.
- [ ] **RDS:** no DB instances, no manual snapshots.
- [ ] **S3:** delete lab buckets.
- [ ] **CloudWatch:** delete lab alarms and log groups.
- [ ] **Secrets Manager:** no lab secrets.
- [ ] Check **every Region** with **Resource Explorer** or **Tag Editor** (`Project=aws-labs`).
- [ ] Next day: open **Billing -> Bills** and confirm charges stopped.

---

## Practice tasks

Do these on your own. Short hints are given; full answers are in `01-Concepts.md`.

1. Use the CLI to list all Regions and the AZ IDs in your Region. Explain why AZ names can differ between accounts but AZ IDs do not.
2. Write an IAM policy that allows a user to start and stop only EC2 instances tagged `Env=dev`. (Hint: condition `aws:ResourceTag/Env`.)
3. Write a bucket policy that denies any request not using HTTPS.
4. Use `aws iam simulate-principal-policy` to prove that a role cannot delete an S3 bucket.
5. Calculate usable IPs in a `/26`, `/27` and `/28` AWS subnet. (Hint: 2^(32-n) - 5.)
6. Design a CIDR plan for a VPC with 3 AZs, each with a public, private-app and private-data subnet, leaving room to grow.
7. Add an S3 gateway endpoint to `lab-vpc` and confirm the private route table has a `pl-xxxx` prefix list route.
8. Create a custom NACL that blocks one IP range but allows all other web traffic. Remember ephemeral ports.
9. Find the latest Amazon Linux 2023 ARM64 AMI ID using SSM public parameters.
10. Enforce IMDSv2 on an existing instance and prove that an IMDSv1 call (curl without token) now fails.
11. Create an EBS snapshot, copy it to another Region, and create a volume from it. Delete all of it afterwards.
12. Create an S3 lifecycle rule that moves `logs/` to Glacier Flexible Retrieval after 60 days and deletes after 400 days.
13. Create a CloudWatch Logs metric filter that counts lines containing `ERROR` in a log group and an alarm on it.
14. Write an EventBridge rule that sends an SNS email when any security group is changed (`AuthorizeSecurityGroupIngress` via CloudTrail).
15. Create an SQS queue with a dead-letter queue (`maxReceiveCount` 3). Send a message, receive it 3 times without deleting, and find it in the DLQ.
16. Create a DynamoDB table (on-demand) with partition key `pk` and sort key `sk`; put and query items with the CLI. Enable TTL.
17. Use Cost Explorer to show your cost by service for the last month and by Region.
18. Use AWS Config (or just the managed rule list) to find which rule detects unrestricted SSH, and explain how you would auto-remediate it.

---

## Challenges (with solutions)

### Challenge 1: The private instance that cannot update

An EC2 instance in subnet `10.0.11.0/24` runs `sudo dnf update` and it hangs. The VPC has an IGW and a NAT Gateway. Find and fix the problem using only CLI/console checks.

<details>
<summary>Solution</summary>

Follow the packet:

1. `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<subnet-id>` - often the subnet is still associated with the **main** route table, which has no `0.0.0.0/0 -> nat` route. Fix: associate the private route table or add the route.
2. Check the NAT Gateway: `State=available`, and its subnet is **public** (its route table has `0.0.0.0/0 -> igw`). A NAT in a private subnet cannot work.
3. Check the NAT has an Elastic IP.
4. Check NACLs: private subnet must allow outbound 80/443 and inbound 1024-65535; the NAT's public subnet NACL must allow the same in both directions.
5. Check the instance SG outbound rules (default allow all).
6. Use **Reachability Analyzer** from the instance ENI to the IGW, and **VPC Flow Logs** for `REJECT`.

For package repositories hosted in S3 (Amazon Linux uses S3-backed repos), an **S3 gateway endpoint** can also give access without NAT.
</details>

### Challenge 2: Cross-account read without access keys

Account A (tools, `111111111111`) runs a CI job on EC2. It must read objects from bucket `artifacts-prod` in account B (`222222222222`). No long-term keys are allowed.

<details>
<summary>Solution</summary>

Option 1 - role in account B (most common):

1. In account B create role `ArtifactReader` with a trust policy:
   ```json
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"AWS":"arn:aws:iam::111111111111:role/ci-ec2-role"},
     "Action":"sts:AssumeRole"}]}
   ```
   and a permissions policy allowing `s3:GetObject` on `arn:aws:s3:::artifacts-prod/*` (and `s3:ListBucket` on the bucket).
2. In account A, give `ci-ec2-role` permission `sts:AssumeRole` on `arn:aws:iam::222222222222:role/ArtifactReader`.
3. CI job: `aws sts assume-role ...` or use a CLI profile with `role_arn` and `credential_source = Ec2InstanceMetadata`.

Option 2 - bucket policy in account B that allows `arn:aws:iam::111111111111:role/ci-ec2-role` directly, plus an identity policy in account A. Both sides must allow (cross-account rule). If the bucket uses SSE-KMS, the KMS key policy in account B must also allow the role to `kms:Decrypt`.
</details>

### Challenge 3: ALB returns 502 only under load

A Node.js app behind an ALB works in tests but shows random 502 errors in production at high traffic. Target health is fine. What is the likely cause and fix?

<details>
<summary>Solution</summary>

Most likely a **keep-alive timeout mismatch**: the ALB reuses connections to targets with an idle timeout of 60 seconds by default. Node.js `server.keepAliveTimeout` defaults to 5 seconds, so the app closes idle connections while the ALB may still send a request on them, and the ALB returns 502.

Fix: set the app keep-alive timeout higher than the ALB idle timeout (for example `server.keepAliveTimeout = 65000` and `server.headersTimeout = 66000`), or lower the ALB idle timeout.

Confirm with ALB access logs (`elb_status_code=502`, `target_status_code=-`) and `HTTPCode_ELB_502_Count`. Other causes to rule out: targets running out of memory and crashing, too few instances (scale out), and malformed responses.
</details>

### Challenge 4: The bill tripled overnight

You receive a Cost Anomaly Detection alert: daily spend went from about 20 USD to 60 USD. Investigate and prevent it from happening again.

<details>
<summary>Solution</summary>

1. **Cost Explorer**, daily granularity, group by **Service**, then by **Usage type** and **Region**.
2. If EC2 in a Region you never use: possible **compromise**. Check CloudTrail for `RunInstances` and `CreateAccessKey`, identify the principal, deactivate its keys, terminate unknown instances, rotate credentials, open an AWS Support case.
3. If "EC2-Other" / `NatGateway-Bytes`: a new workload pulls lots of data through NAT (for example container images or S3). Fix with S3/ECR VPC endpoints, image caching.
4. If CloudWatch: a debug log level or log loop. Reduce log level, set retention.
5. If data transfer: new public traffic or cross-Region replication; consider CloudFront.

Prevention: Budgets with forecast alerts, Cost Anomaly Detection per service, tag policies + cost allocation tags, SCP to deny unused Regions and expensive instance families, scheduled shutdown of dev, regular review of Trusted Advisor / Compute Optimizer.
</details>

### Challenge 5: Design DR for a web app with RTO 1 hour and RPO 5 minutes

The app runs in `eu-central-1`: ALB + ASG + RDS PostgreSQL Multi-AZ + S3 uploads. Budget is limited. Design the DR plan in a second Region.

<details>
<summary>Solution</summary>

RTO 1 hour and RPO 5 minutes fit **pilot light** (or a small warm standby).

- **Infrastructure:** all resources defined in IaC (CloudFormation/Terraform), already deployed in `eu-west-1` with ASG desired capacity 0 (pilot light) or 1 (warm standby). AMIs copied with Image Builder distribution, or containers in ECR with cross-Region replication.
- **Database:** cross-Region **read replica** in `eu-west-1` (asynchronous, lag usually seconds - meets RPO 5 minutes). On disaster: promote the replica. Alternative: Aurora Global Database for faster, managed failover.
- **Files:** S3 **Cross-Region Replication** (with Replication Time Control if you need a 15-minute SLA).
- **Secrets and keys:** Secrets Manager replication, KMS multi-Region keys.
- **DNS:** Route 53 failover routing with health checks, low TTL.
- **Runbook:** promote DB, scale ASG, check app config points to the new DB endpoint, switch DNS, verify. Automate as much as possible.
- **Quotas:** request service quotas in the DR Region in advance.
- **Test** a DR drill every quarter and measure real RTO/RPO.
</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
