<!-- READ AND CARRY OUT THE BELOW BEFORE DEPLOYING account-factory.yaml -->

# Introduction
With the account factory you can provision new accounts and enroll existing accounts, and you can standardize your account and network configurations for creating multiple accounts.

# Modify Account factory network configuration
When provisioning a new account, Control Tower will create a VPC network based on the parameters set in the Network configuration section of the Account factory menu. This network replaces the default VPC available on new account. It's important to note that at this time the settings in account factory are static.

For example, if you wanted to create multiple accounts with non-overlapping default networks for use in a VPC peering application, you would need to manually set the IP range in account factory before enrolling each account. This is impractical for some applications, and a customer may choose to disable this feature.

# Disable Account factory network configuration
On the Control Tower console, select Account factory from the left sidebar.
In the Account factory page, under Network configuration, choose Edit button.
Under Edit account factory network configuration, deselect all regions and click Save. This disables the AWS Control Tower provided VPC.
After selecting the required options, click on Save.
Wait for green Success notification on top of the page.

<!-- Service Catalog -->
When you create an AWS landing zone with Control tower, it automatically provisions a Service Catalog product called AWS Control Tower Account Factory.

This is how it works:

1. Control Tower creates a Service Catalog portfolio containing the Account Factory product.
2. Account Factory is the standard way to vend (create) new accounts that are automatically enrolled in Control Tower — meaning they get the baseline guardrails, Config recording, CloudTrail logging, etc.
3. You can provision new accounts through it via:
- The Control Tower console (the UI)
- Service Catalog directly
- CloudFormation (by provisioning a AWS::ServiceCatalog::CloudFormationProvisionedProduct — which is likely what your account-factory.yaml does)
- APIs/CLI for automation