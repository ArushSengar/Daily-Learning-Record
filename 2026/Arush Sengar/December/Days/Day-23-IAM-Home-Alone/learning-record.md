# 2026-12-23 — TryHackMe Advent of Cyber Day 23: IAM Home Alone (AWS Cloud Security)

## Learning Focus
- Completed the TryHackMe `IAM Home Alone` room with 100% completion.
- Explored basic AWS enumeration and privilege escalation in a cloud environment.
- Followed an access path involving a temporary IAM user, role assumption, S3 object access, and an AWS Lambda function.

## Room Tasks
1. Introduction
2. Enumeration
3. Finding A Way
4. Escalation
5. Unlock
6. Epilogue

## Learning Objectives
- Enumerate users, policies, and roles from the AWS Console.
- Understand and perform IAM role assumption using Switch Role.
- Read objects from an S3 bucket when the active role permits it.
- Use the AWS Lambda console's Test feature to run a function.

## Concepts and Hands-On Areas
- **AWS Identity and Access Management (IAM):** IAM users represent identities in an AWS account. Permissions may be attached directly or provided through groups and policies.
- **IAM Policy Review:** Policy statements define which actions are allowed and which resources those actions apply to. Reviewing them helps establish what an identity can do.
- **Role Trust Relationships:** A role has its own permissions, but its trust policy determines which users, roles, or services may assume it.
- **AWS STS – AssumeRole:** Role assumption temporarily provides credentials for a role. In the AWS Console, the related workflow is presented as Switch Role.
- **Access Path from a Temporary User:** The room demonstrates how a temporary identity with a scoped `sts:AssumeRole` permission can move into a trusted role rather than having broad permissions directly.
- **Amazon S3:** The assumed role can access bucket objects when its policy allows it. The room uses an object in the bucket to identify the next role in the scenario.
- **AWS Lambda:** The next role has permissions to view and invoke a Lambda function. The console's Test feature runs the function with supplied input and returns a result.
- **Cloud Privilege Escalation:** The room connects IAM permission review, role trust, S3 access, and Lambda invocation into a multi-step cloud access path.
- **Least Privilege:** Limit identities, role trust, and service permissions to the minimum required access. Review role chains, not just each user's direct permissions.

## Key Takeaway
Cloud access is not defined by a username alone. To understand an identity's real reach, follow its permissions, the roles it can assume, and the services those roles can access. Reviewing trust policies and role chains helps identify unintended paths to wider access.

## LinkedIn Post Draft

**Question: Could an AWS account with limited permissions still reach sensitive cloud resources through a role it is allowed to assume?**

A user's direct permissions don't always tell the whole story. In AWS, trust relationships and role assumption can open another path.

Today, I completed **Day 23 of Advent of Cyber 2026 – "IAM Home Alone"** on [**TryHackMe**](https://www.linkedin.com/company/tryhackme/). ☁️

This challenge focused on **AWS Enumeration and Privilege Escalation**, exploring how IAM users, policies, roles, and connected services can form an access path through a cloud environment.

The Day 23 walkthrough creator featured by TryHackMe is **Tech With Jono**.

Here are some concepts I explored:

• **IAM Enumeration:** Reviewing AWS users, attached policies, and roles to understand what an identity can access.

• **Policy & Trust Relationships:** Checking both what a role can do and which identities are allowed to assume it.

• **AWS STS – AssumeRole:** Using Switch Role to temporarily work with the permissions of another trusted role.

• **Amazon S3:** Accessing bucket objects when the active role has the required permissions.

• **AWS Lambda:** Using the console's Test feature to run a function with the required input and inspect its response.

**My biggest takeaway:** Cloud access is not defined by a username alone. To understand an identity's real reach, you need to follow its permissions, the roles it can assume, and the services those roles can access.

This challenge gave me another opportunity to understand how identity and access management decisions can affect security across an AWS environment.

✅ Day 23 completed — 100%.

**Question for the security community:** When auditing AWS IAM, do you start with a user's attached policies or map every role that identity is trusted to assume?

#TryHackMe #AdventOfCyber2026 #AWS #CloudSecurity #IAM #AWSIAM #CyberSecurity #LearningInPublic

## Source
- TryHackMe room: https://tryhackme.com/room/awssecurity-aoc2026-qajqc5u42z
- TryHackMe Advent of Cyber 2026 creator directory: https://tryhackme.com/adventofcyber26/creators
- The official creator directory lists Tech With Jono as the Day 23 Cloud Security creator.
- The room learning objectives and hands-on sequence were checked against the official TryHackMe room page.
- Completion status and the six task titles were transcribed from the screenshot supplied on 2026-12-23.
- No access codes, passwords, role identifiers, or flags are reproduced in this record.
