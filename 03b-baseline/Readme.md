<!-- Baselines -->

AWS Control Tower baselines allow you to set a governance standard at the Organizational Unit (OU) level, rather than at the landing zone level, if your business requires it. Registering an OU with AWS Control Tower through CloudFormation automates the process of extending Control Tower's governance. This method uses Infrastructure as Code (IaC) , allowing for version-controlled, repeatable configurations. By using CloudFormation, you can integrate OU registration into existing deployment pipelines, ensuring consistency and reducing manual errors.

The process uses a CloudFormation template with the AWS::ControlTower::EnabledBaseline  resource type. This specifies the target OU, baseline, and necessary parameters. 
When the stack is created, it triggers the registration in Control Tower, applying the specified governance controls to the new OU.

<!-- Cleanup -->
Delete the template stack after practice before continuing