<!-- About Detective Controls -->
https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html

A detective control detects noncompliance of resources within your accounts, such as policy violations, and provides alerts through the dashboard. Detective controls do not prevent actions from occurring and are implemented using AWS Config rules.

AWS Control Tower enables AWS Config on all governed regions within enrolled accounts, so that it can monitor compliance through detective controls, record resource changes, and deliver resource change logs to the log archive account.


What is the difference in using AWS::Config::OrganizationConfigRule for detective control and  AWS::ControlTower::EnabledControl as shown in 04-detective-controls/detective-controls-config.yaml and 07/control-tower-control/ct-enabled-controls.yaml respectively?

Here's a comparison of the two approaches:

AWS::Config::OrganizationConfigRule (Module 04) vs AWS::ControlTower::EnabledControl (Module 07)
These use two different AWS services to achieve similar detective goals, but they differ in management plane, scope, lifecycle, and integration depth.

# 1. Management Plane
***S/N                        Config OrganizationConfigRule	                           ControlTower EnabledControl***
   Service	                  AWS Config (directly)	                                 AWS Control Tower

   Deployed from	            Management account via Organizations	                  Management account via Control Tower

   Underlying mechanism	      Directly creates Config rules across member accounts	      Control Tower enables a managed control from its Controls Library(Config rule, an SCP, or a CFN hook) 


With AWS::Config::OrganizationConfigRule, you're talking to AWS Config's API directly. 
With AWS::ControlTower::EnabledControl, you're asking Control Tower to manage the rule for you as part of its governance framework.


# 2. Scope & Targeting
Config OrganizationConfigRule: Deploys the rule to all accounts in the entire organization (or accounts you exclude). There's no native way to target a specific OU — it's org-wide.

ControlTower EnabledControl: Targets a specific OU via TargetIdentifier. In your template, different controls go to different OUs (Production, Workloads, Sandbox), giving you per-OU granularity. For example, DetectEBSEncryption → ProductionOUArn only, while DetectS3PublicRead → WorkloadsOUArn.

# 3. Control Types — Not Just Detective
AWS::Config::OrganizationConfigRule can only do detective controls (evaluate resource compliance after the fact).

AWS::ControlTower::EnabledControl is a unified interface that covers all three control behaviors through a single resource type:

***Behavior	      Underlying Mechanism	                  Example in your template**
   Preventive	   Service Control Policy (SCP)	         AWS-GR_RESTRICTED_SSH (blocks SSH at the API level)
   Detective	   AWS Config rule (managed by CT)	      AWS-GR_S3_BUCKET_PUBLIC_READ_PROHIBITED
   Proactive	   CloudFormation Hook	                  CT.S3.PR.1 (blocks non-versioned S3 buckets at deploy time)

This is a key advantage: in Module 07, the same AWS::ControlTower::EnabledControl resource type handles preventive SCPs (lines 48–87), detective Config rules (lines 104–153), and proactive hooks (lines 162–205).

# 4. Lifecycle & Drift Management
Config OrganizationConfigRule: You own the full lifecycle. If someone deletes the rule in a member account, Config will re-deploy it, but Config has no higher-level governance awareness. You manage naming, remediation (like the S3EncryptionRemediation SSM document on line 296), and conformance packs yourself.

ControlTower EnabledControl: Control Tower manages drift detection and remediation natively. If a control gets disabled or tampered with, CT detects the drift and can re-apply it. The controls also appear in the CT console's Controls Library, giving you a central dashboard without extra tooling.

# 5. Customization
Config OrganizationConfigRule offers more flexibility: custom InputParameters (e.g., maxAccessKeyAge: 90 on line 146, detailed IAM_PASSWORD_POLICY params on lines 160–166), custom Lambda-backed rules, conformance packs, and auto-remediation.

ControlTower EnabledControl accepts limited Parameters (e.g., the Exemption key on line 169), but you're restricted to the controls AWS has published in the Controls Library. You can't bring your own rule logic.

# 6. When to Use Which

***Use Case	                                                                                    Recommendation***
You run Control Tower and want managed governance with drift protection	                        AWS::ControlTower::EnabledControl

You need per-OU targeting with one resource type for preventive + detective + proactive	        AWS::ControlTower::EnabledControl

You need custom rules (e.g., tag validation with specific logic, custom Lambda evaluators)	    AWS::Config::OrganizationConfigRule

You need auto-remediation (SSM Automation documents)	                                        AWS::Config::OrganizationConfigRule + RemediationConfiguration

You want parameterized rules with detailed inputs	                                            AWS::Config::OrganizationConfigRule

You don't use Control Tower	                                                                    AWS::Config::OrganizationConfigRule (only option)
