# Chukky-CT

# Docs for reference 
# Prerequisites: https://docs.aws.amazon.com/controltower/latest/userguide/lz-apis-cfn-setup.html

# Landing Zone: https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-controltower-landingzone.html

# Landing Zone cfn sample : https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-organizations-organization.html#aws-resource-organizations-organization-return-values

# Landing zone manifest: https://docs.aws.amazon.com/controltower/latest/userguide/lz-manifest-file.html

# Landing zone schemas: https://docs.aws.amazon.com/controltower/latest/userguide/landing-zone-schemas.html


### AWS Control Tower — CloudFormation Implementation

Progressive CloudFormation templates implementing every concept from the

> 🏷️ **Landing Zone Version: 4.0** — CT-managed org CloudTrail · region-deny
> guardrails · Identity Center integration · backup policy support

---

## 📂 Modules

chukky-ct — Complete AWS Control Tower as CloudFormation deployed in us-east-1
14 files across 12 progressive modules, mirroring the full lab from setup to cleanup:

Module	Folder	What It Implements
01	01-landing-zone/	AWS::ControlTower::LandingZone, centralized logging bucket (KMS-encrypted, lifecycle, object lock), org-wide CloudTrail, Config recorder

02	02-organizational-units/	Security / Sandbox / Workloads (Production + Staging) / Infrastructure / PolicyStaging / Suspended OUs + Lambda custom resource to register OUs with CT

03	03-account-factory/	Service Catalog portfolio & product, launch constraints, sample account provisioning via CloudFormationProvisionedProduct, tag policy

04	04-preventive-controls/	8 SCPs: deny root, region restriction, deny leave org, protect CT resources, deny S3 public access, deny disable EBS encryption, deny unencrypted S3 uploads, deny IAM user creation

05	05-detective-controls/	15 Org Config Rules: S3 encryption/public, EBS/RDS encryption, CloudTrail, VPC flow logs, access key rotation, password policy, root MFA, SSH, Lambda access, required tags, GuardDuty + conformance pack + auto-remediation

06	06-proactive-controls/	4 CloudFormation Hook Lambdas: S3 encryption & public access, security group SSH/RDP, RDS encryption & public access, IAM wildcard policy validation

07	07-control-tower-controls/	18 AWS::ControlTower::EnabledControl resources: preventive, detective, and proactive CT-native controls across Production, Workloads, Sandbox OUs

08	08-customizations-cfct/	CfCT CodePipeline (Source → Validate → Approve → Deploy), CodeBuild projects with cfn-lint/cfn-nag, KMS encryption, EventBridge S3 trigger + sample manifest.yaml

09	09-account-factory-terraform/	AFT prerequisites: VPC with VPC endpoints, 4 CodeCommit repos, DynamoDB tracking table, Step Functions state machine, SSM parameters

10	10-lifecycle-events/	EventBridge rules for CreateManagedAccount, UpdateManagedAccount, drift detection, GuardDuty findings + Lambda handlers that baseline new accounts automatically

11	11-monitoring-compliance/	Config Aggregator, Security Hub (FSBP + CIS standards), CloudWatch dashboard, metric filters (root usage, unauthorized calls, no-MFA logins), cost anomaly detection

12	12-cleanup/	Cleanup Lambda orchestrator with dry-run mode + detailed manual cleanup instructions in Outputs


# Key design choices:
Every resource is tagged with Project: chukky-ct for easy identification and cleanup
Cross-stack references via Export/ImportValue chain the modules together
KMS encryption applied to all data at rest (S3, SNS, pipelines)
Least-privilege IAM throughout — no broad * permissions except where CT requires it
Dry-run cleanup — Module 12 defaults to safe mode before you flip the switch

---

## 🚀 Deployment Order

Deploy in numerical order. Each module builds on the previous one.

```bash
# From the management account
aws cloudformation deploy --template-file 01-landing-zone/landing-zone.yaml \
  --stack-name chukky-ct-landing-zone --capabilities CAPABILITY_NAMED_IAM

# Continue with 02, 03, ... in order
```

---

## ✅ Prerequisites

- AWS Organizations already enabled (or willingness to enable it)
- Management account access with `AdministratorAccess`
- AWS CLI v2 configured
- Some templates require Control Tower to be active before deployment

---

## 🏗️ Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                         AWS Organization                             │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  Root                                                          │  │
│  │                                                                │  │
│  │  ├── Security OU                                               │  │
│  │  │   ├── Audit Account (Security Tooling)                      │  │
│  │  │   └── Log Archive Account                                   │  │
│  │  │                                                             │  │
│  │  ├── Sandbox OU                                                │  │
│  │  │   └── Developer Sandbox Accounts                            │  │
│  │  │                                                             │  │
│  │  ├── Workloads OU                                              │  │
│  │  │   ├── Production OU                                         │  │
│  │  │   │   └── Prod Workload Accounts                            │  │
│  │  │   └── Staging OU                                            │  │
│  │  │       └── Staging Workload Accounts                         │  │
│  │  │                                                             │  │
│  │  ├── Infrastructure OU                                         │  │
│  │  │   ├── Networking Account                                    │  │
│  │  │   └── Shared Services Account                               │  │
│  │  │                                                             │  │
│  │  ├── PolicyStaging OU                                          │  │
│  │  └── Suspended OU                                              │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Controls:    SCPs ── Config Rules ── CF Hooks ── CT Guardrails      │
│  Automation:  CfCT Pipeline ── AFT ── Lifecycle Events               │
│  Monitoring:  CloudWatch ── SNS ── Config Aggregator                 │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Updated to Control Tower Landing Zone v4.0

### What changed

#### CloudTrail — now CT-managed

| | v3.3 | v4.0 |
|---|---|---|
| **How** | Standalone `AWS::CloudTrail::Trail` resource | `cloudTrail.enabled: true` in LZ manifest |
| **Effect** | You create and manage the org trail | CT creates, configures, and manages it automatically |

#### Region Deny — built into the manifest

| | v3.3 | v4.0 |
|---|---|---|
| **How** | Manual SCP required (`04-preventive-controls/`) | `regionDeny.enabled: true` in LZ manifest |
| **Effect** | You author and attach the SCP yourself | CT enforces governed-regions as a preventive guardrail |

#### Identity Center — integrated

| | v3.3 | v4.0 |
|---|---|---|
| **How** | Configured separately outside CT | `identityCenter.enabled: true` in LZ manifest |
| **Effect** | IAM Identity Center set up independently | CT manages Identity Center lifecycle |

#### Backup Policy — new opt-in

| | v3.3 | v4.0 |
|---|---|---|
| **How** | Not available | `backupPolicy.enabled: false` in LZ manifest |
| **Effect** | — | Org-level AWS Backup policy applied to governed accounts when enabled |

#### KMS key policy — broadened for CT service

| | v3.3 | v4.0 |
|---|---|---|
| **Principals** | `cloudtrail.amazonaws.com`, `config.amazonaws.com` | Added `controltower.amazonaws.com`, Log Archive account, Audit account |
| **Manifest ref** | Key referenced only by standalone trail | `centralizedLogging.configurations.kmsKeyArn` — CT uses it for the managed trail |

#### Template parameters & outputs

| | v3.3 | v4.0 |
|---|---|---|
| **New params** | — | `RegionDenyEnabled`, `IdentityCenterEnabled`, `BackupPolicyEnabled` |
| **Removed output** | `OrganizationTrailArn` export | — |
| **New outputs** | — | `LandingZoneVersion`, `CTManagedTrailNote`, `RegionDenyEnabled`, `IdentityCenterEnabled` |

### Cross-module impacts

- **`04-preventive-controls/`** — Region Restriction SCP annotated as
  superseded by CT v4.0 `regionDeny` when enabled
- **`08-customizations-cfct/sample-manifest.yaml`** — Region Restriction SCP
  entry commented out with note pointing to v4.0 `regionDeny`

---

