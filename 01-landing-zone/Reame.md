<!-- Email Verification -->

During the setup process you will receive a number of automatically generated emails (with the sender no-reply-aws@amazon.com  or no-reply@sns.amazonaws.com ). You should look for these in the relevant inbox(es), then follow these steps.

<!-- AWS Organizations email verification request -->

This is sent to the management account email address. Click on Verify your email address. Once verified, you can now invite existing AWS accounts to join your organization.

<!-- Invitation to join AWS IAM Identity Center -->
This is sent to the management account email address.

- Click on Accept invitation,
- You will be redirected to enter a New password for the AWS IAM Identity Center user,
- Confirm the password,
- Click on Set new password.
- You will then be redirected to log into the AWS IAM Identity Center user portal with these credentials.
- Bookmark the portal URL your convenience during the workshop.

<!-- AWS Notification - Subscription Confirmation -->
This is sent to the audit account email address.

-Click on Confirm subscription.
-The Audit account user email will receive a SNS subscription confirmation email for every region that you selected.

# ## if backup is set to true, comment out above backup property and add the following configuration will be applied
# # # make sure to have the BackupAdmin and Central Backup accounts created before enabling this configuration
# backup:
#   enabled: true
#   configurations:
#     centralBackup:
#       accountId: !Ref CentralBackupAccountId
#     backupAdmin:
#       accountId: !Ref BackupAdminAccountId
#     kmsKeyArn: !GetAtt LoggingKMSKey.Arn # or another key of your choice

# ── Reminder to 'backup' property above AWS Backup (v4.0) ─────────────────────────────────────────
# Enables organization-level AWS Backup through Control Tower.
#
# Prerequisites (see backup-prerequisites docs):
#   1. Central Backup account — stores central vault & cross-account copies
#   2. Backup Admin account  — delegated admin, hosts BAM report plans
#   3. Multi-region KMS key  — must have replicas in every governed region
#      (create replicas manually; CFN does not replicate KMS keys)
#
# What CT creates automatically when backup is enabled:
#   Central Backup acct → aws-controltower-central-backupvault-* (all governed regions)
#   Backup Admin acct   → BAM report plans + S3 bucket for BAM logs
#
# After LZ create/update, enable BackupBaseline on each OU:
#   Console: OU details page → Enable backup
#   API:     EnableBaseline API with BackupBaseline identifier
#
# Per-OU resources CT creates (via BackupBaseline):
#   - Local vault: aws-controltower-local-backupvault-*
#   - IAM role:    aws-controltower-BackupRole
#   - 4 backup plans: hourly / daily / weekly / monthly
#     (aws-controltower-{hourly,daily,weekly,monthly}-backup-plan)
#
# Tag resources for backup frequency:
#   aws-control-tower-backuphourly  : true  → 2-week local, no central copy
#   aws-control-tower-backupdaily   : true  → 2-week local, 1-month central
#   aws-control-tower-backupweekly  : true  → 1-month local, 3-month central
#   aws-control-tower-backupmonthly : true  → 3-month local, 3-month central
