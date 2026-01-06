# IAM Users and Groups

IAM = Identity and Access Management, Global service
Root Account created by default shouldn't be used or shared
Groups only contain users not other groups
Users can belong to multiple groups

In Aws you apply the least privilege principle. Don't give more permissions than a user needs.

Inline policy are permissions that is attached to a user directly not a group

# IAM Policies structure

1: Consists of 
  . Version: Policy language version always include "2012-10-17"
  . Id: An identitfier for the policy (optional)
  . Statement one or more individual statements (required)

2: Statement consists of
  . Sid: an identitfier for the statement (optional)
  . Effect: whether the statement allows or denies access (Allow, Deny)
  . Principal: Account/user/role to which this policy applied to
  . Action: list of actions this policy allows or denies
  . Resource: List of resources to which the actions applied to
  . Condition: Condition for when this policy is in effect

# IAM Password Policy

In AWS, you can setup a password policy
Set a minimum password length
Allow all IAM users to change their own password
Require users to change their password after some time (Password expiration)
Prevent password re-use.

# IAM MFA

MFA devices options 
1: Virtaul MFA device
2: Universal 2nd factor (U2F) Security Key
3: Hardware key Fob MFA Device

# How Can users access AWS

1: Aws management console (protected by password + mfa)
2: Aws command line interface (CLI) (protected by access keys)
3: Aws Software development kit (SDK) (protected by access key and secret keys)

# Install aws cli on mac

1: brew update
2: brew install awscli
3: aws --version to see the version

# Configure aws cli

1: ```aws configure``` which will prompt you to enter your access key, secret key and region.

# AWS cloudshell

Aws cloud shell has lots of abilities. Everything you can do on terminal you can do on cloudshell. Also you can create folders and files which will persists even after refreshing.

# IAM roles

IAM allow aws services or resources to carry out action on aws.

# IAM security tools

1: IAM credential report(account-level)
2: IAM Last Accessed (User-level)

# IAM Best practices

1: Don't use root account except for AWS account setup
2: One physical user = One AWS user
3: Assign users to groups and assign permissions to groups
4: Create a strong password policy
5: Use and enfore the use of MFA
6: Create and Use roles for giving permissions to AWS services
7: Use access keys for programatic access (CLI/SDK)
8: Audit permissions of your account using IAM credentials report and IAM last accessed.
9: Never share IAM users and Access keys

# Shared Responsibility Model for IAM

AWS:
 . Infrastructure (Gobal network security)
 . Configuration and vulnerability analysis
 . Compliance validation

YOU:
  . Creating users, groups, policies, management and monitoring
  . Enable MFA on all account
  . Rotate all your keys often
  . Use IAM tool to apply permissions
  . Analyze access patterns and review permissions.