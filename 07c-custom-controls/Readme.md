<!-- Custom Controls -->
# Overview
The controls catalog contains many controls to help you achieve your governance objectives but occationally, you may need to develop one to meet your specific needs. These labs show examples of how to deploy custom controls alongside AWS Control Tower.

<!-- Usecase: Control AMI Use -->
we will create a declarative policy to Control the discovery and use of Amazon Marketplace AMIs in the Sandbox Account

To control the discovery and use of Amazon Machine Images (AMIs) by users in your AWS account, you can use the allowed AMIs feature of Amazon EC2 which is specific to a single AWS account.

Using a declarative policy , allows you to apply the settings across multiple accounts of your AWS Organization. When a declarative policy is in use, you can't modify the settings directly within an account. Once attached, the configuration is always maintained even when the service adds new features or APIs.

# How does declarative policy works?
Declarative policies are enforced in the service's control plane, which is an important distinction from authorization policies such as service control policies (SCPs) and resource control policies (RCPs). While authorization policies regulate access to APIs, declarative policies are applied directly at the service level to enforce durable intent. This ensures that the baseline configuration is always enforced, even when new features or APIs are introduced by the service.

Refer to documentation of declarative Policies  for more information: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative_policies.html

# Prerequisites
Before you start this lab, make sure the following pre-requisites are met:
    - An AWS Organization.

    - Sandbox OU with an account or any OU of choice and chnage template accordingly.

    - Enabling trust access is required

You must enable trusted access for the service (EC2) where the declarative policy will enforce a baseline configuration. 
This creates a read-only service-linked role that is used to generate the account status report of what the existing configuration is for accounts across your organization.


Summary — 6 EC2 Declarative Policies
#	Policy	                        Attribute	                Effect
1	Allowed Images Settings	        allowed_images_settings	        Restricts AMIs to approved providers (Amazon, self, golden AMI account). 
                                                                    Supports audit_mode → enabled rollout. Optional golden AMI criteria with name pattern + max age.

2	Instance Metadata Defaults	    instance_metadata_defaults	    Enforces IMDSv2 (http_tokens: required), hop limit 2, metadata tags enabled

3	Image Block Public Access	    image_block_public_access	    Blocks public sharing of AMIs

4	VPC Block Public Access	        vpc_block_public_access	        Blocks inbound internet via IGWs (configurable: ingress-only or bidirectional)

5	Snapshot Block Public Access	snapshot_block_public_access	    Blocks all public sharing of EBS snapshots

6	Serial Console Access	        serial_console_access	            Disables EC2 serial console