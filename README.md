<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)

**Author:** Sheika Abuthair  
**Email:** sheikaabuthaircyber11@gmail.com

---

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I learned the fundamentals of AWS Cloud Security using the AWS Identity and Access Management (IAM) service. The goal was to implement role-based access control by creating IAM users, defining custom IAM policies, and granting limited permissions to a development environment.

### Tools and concepts

In this project, I learned how to use **AWS Identity and Access Management (IAM)** and **Amazon EC2** to implement secure access control in the cloud. I created EC2 instances for **Development** and **Production** environments, used **tags** to organize resources, and created **IAM policies** to control access based on the principle of least privilege. I also learned how to create **IAM users**, **user groups**, and an **account alias**, and how attaching policies to groups simplifies permission management. Finally, I tested the setup by logging in as an IAM user and verifying that access was limited to the Development EC2 instance while other resources remained restricted.


### Project reflection

It took me approximately 1–2 hours to complete this project. During this time, I launched EC2 instances, created and configured IAM policies, set up IAM users and user groups, assigned permissions, and tested access controls to ensure the intern could access only the Development EC2 instance while being restricted from the Production environmen

---

## Tags

### What I did in this step

In this step, we are launching two Amazon EC2 instances to provide additional computing power for the Prod and Dev environment.

### Understanding tags

Tags are key-value pairs that you can attach to AWS

### My tag configuration

I assigned the **Env** tag to both EC2 instances to identify their environments. One instance was tagged with **Env = Production** and the other with **Env = Development**. These tags help organize resources, simplify management, support access control through IAM policies, and make it easier to distinguish between production and development environments.


![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, we are creating an IAM (Identity and Access Management) policy that grants access only to the Development EC2 instance.

### Understanding IAM policies

IAM Policies are JSON-based permission rules that define what actions a user, group, or role can perform on AWS resources. They control access by specifying which resources can be accessed and what operations are allowed or denied. In this project, the IAM policy grants the intern access to the Development EC2 instance while restricting access to the Production EC2 instance, helping maintain security and follow the principle of least privilege.

### The policy I set up

I set up the IAM policy using JSON, which allowed me to directly define the permissions, resources, and access controls in a policy document for the Development EC2 instance.

### Policy effect

The effect of my IAM policy is that it allows users to view the Development EC2 instance and see its details and descriptions, while preventing them from modifying or deleting tags and restricting access to the Production EC2 instance. This ensures that users can monitor and inspect the development environment without making unauthorized changes, helping maintain security and proper resource management.

### Understanding Effect, Action, and Resource

In an IAM JSON policy, Effect, Action, and Resource are the key elements that define permissions. Effect specifies whether the action is Allowed or Denied. Action defines the AWS operations that a user can perform, such as ec2:DescribeInstances or ec2:StartInstance

---

## My JSON Policy

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

              In this step, we are creating an AWS Account Alias to make it easier for users to log in to the AWS account. Instead of using the default AWS account ID in the sign-in URL, users can use a custom and memorable account name. This simplifies the login process for the intern and other team members, making it quicker and easier to access the AWS Management Console while maintaining secure access through their IAM user credentials.

### Understanding account aliases

An Account Alias is a custom, user-friendly name assigned to an AWS account.

### Setting up my account alias

Creating an account alias took me 30 Sec .

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, we are creating an IAM User Group and an IAM User to provide secure access to the AWS account. The user group is used to manage permissions for all NextWork interns in one place, making it easier to assign and update access rights. We then create a dedicated IAM user for the new intern, giving them their own username and password to log in to AWS. This approach improves security by avoiding the sharing of account credentials and ensures that the intern only receives the permissions assigned to their group, such as access to the Development EC2 instance but not the Production instance.

### Understanding user groups

IAM User Groups are collections of IAM users that share the same permissions in AWS. Instead of assigning permissions to each user individually, you can assign permissions to a group and then add users to that group.

### Attaching policies to user groups

Attaching the IAM policy to the user group means that all users within that group automatically inherit the permissions defined in the policy.

### Understanding IAM users

AM Users are individual identities created in AWS Identity and Access Management (IAM) that represent a person or application needing access to AWS resources

---

## Logging in as an IAM User

### Sharing sign-in details

There are two ways to share a new IAM user's sign-in details. The first is by downloading the CSV file generated during user creation, which contains the user's sign-in URL, username, and temporary password. The second is by manually copying and securely sharing the sign-in URL, username, and temporary password with the user. Both methods allow the user to log in to the AWS Management Console using their own IAM account credentials.

### Observations from the IAM user dashboard

When I logged in using the new IAM user account, I observed that the user could access the **EC2 service** and view the **Development EC2 instance** as permitted by the IAM policy. However, when attempting to access other AWS services, I received **"Access Denied"** or permission error messages because the user had not been granted permissions for those services. This confirmed that the IAM policy was working correctly by restricting access only to the resources required for the intern's role, following the principle of least privilege.


![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, we are logging into AWS using the IAM user account created for the intern and testing the permissions assigned through the IAM group and policy. The goal is to verify that the intern can access and manage the Development EC2 instance while being restricted from accessing the Production EC2 instance. This confirms that the IAM policy is working correctly and that the principle of least privilege has been successfully implemented, ensuring secure and controlled access to AWS resources.

### Testing policy actions

The action I performed on both EC2 instances was stopping the instances. I was able to stop the Development EC2 instance because my IAM policy allowed that action. However, when I attempted to stop the Production EC2 instance, the action was denied due to the permissions defined in the IAM policy, which restricted access to production resources.

### Stopping the production instance

When I tried to stop the Production EC2 instance, the action was denied, and I received an Access Denied error message. This happened because the IAM policy only granted permissions for the Development EC2 instance and did not allow actions on the Production instance. This confirmed that the policy was working correctly and successfully protecting the production environment from unauthorized changes.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

When I tried to stop the Development EC2 instance, the action was successful because my IAM policy granted permission to perform the stop action on the development environment. The instance changed from the Running state to the Stopping state and then to the Stopped state, confirming that the assigned permissions were working correctly.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

n this secret mission, we are using the IAM Policy Simulator to test and verify the permissions assigned to an IAM user or group without making any changes to actual AWS resources. The Policy Simulator allows us to check whether specific actions are allowed or denied based on the attached IAM policies. This helps ensure that the intern has access to the Development EC2 instance while being restricted from the Production EC2 instance, without the risk of accidentally stopping, modifying, or deleting resources. It is a safe and efficient way to validate access controls and troubleshoot IAM permissions.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is used to safely test and verify IAM permissions without affecting real AWS resources. It helps determine whether a user, group, or role is allowed or denied specific actions based on their attached policies. This is useful for troubleshooting access issues, validating security configurations, and ensuring that users have the correct level of access before working with actual resources. In this project, the Policy Simulator can confirm that the intern has access to the Development EC2 instance while being restricted from the Production EC2 instance, without the risk of accidentally impacting the environment.

### How I used the simulator

The IAM Policy Simulator showed that the intern's IAM user was allowed to perform the actions specified in the policy on the Development EC2 instance.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-security-iam_069d8a621)

---

---
