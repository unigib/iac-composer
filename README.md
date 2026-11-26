<img src="./logo.png" alt="University of Gibraltar logo" width="240">

# University of Gibraltar

## AWS Infrastructure Composer Student Labs

These labs use [AWS Infrastructure Composer](https://console.aws.amazon.com/composer/home) to create and save CloudFormation infrastructure templates.

## Before you begin

- Use an AWS training account and the region provided by your instructor.
- For Lab 1, you need an existing **public Route 53 hosted zone** and a domain or subdomain in that zone. Use a training domain, not a personal production domain.
- Your account needs permission to use Infrastructure Composer, CloudFormation, EC2, IAM, and Route 53.
- Lab 1 creates billable AWS resources. Delete its CloudFormation stack when finished.
- Never put AWS access keys, passwords, or other secrets in a template.

## Lab 1: Create an EC2 web server with a Route 53 URL

### Goal

Build and deploy a small web server on EC2, then open it using a DNS name such as `web.example.com`.

### 1. Start a Composer project

1. Open Infrastructure Composer and choose **Create project**.
2. Build the resources below on the canvas. Use the template/code editor for properties that are not available on the visual cards.
3. Use your instructor-provided VPC and public subnet. In a training account, these may be the default VPC and one of its public subnets.

### 2. Add and configure resources

Create these CloudFormation resources and connect the references between them:

| Resource | Required configuration |
| --- | --- |
| `AWS::EC2::SecurityGroup` | Use the selected VPC. Allow inbound TCP port 80 for the lab website. Do not open SSH (port 22) to the internet. |
| `AWS::IAM::Role` | Allow EC2 to assume the role and attach `AmazonSSMManagedInstanceCore`. |
| `AWS::IAM::InstanceProfile` | Add the EC2 role to the instance profile. |
| `AWS::EC2::Instance` | Use an Amazon Linux 2023 AMI, instance type `t3.micro`, the selected public subnet, the security group, and the instance profile. Add user data to install and start Apache (`httpd`) and write a simple `index.html`. |
| `AWS::EC2::EIP` | Set `Domain` to `vpc` to allocate a stable public IPv4 address. |
| `AWS::EC2::EIPAssociation` | Associate the Elastic IP with the EC2 instance. |
| `AWS::Route53::RecordSet` | Set the hosted zone ID to your training zone, the name to your chosen subdomain, the type to `A`, and the resource record to the Elastic IP address. |

Use parameters for the VPC ID, subnet ID, hosted zone ID, and DNS name so the template can be reused. For the instance AMI, use the public Systems Manager parameter `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64` rather than hard-coding an AMI ID.

### 3. Review, deploy, and test

1. Check the canvas and generated template. Confirm that the instance uses the security group and instance profile, the Elastic IP is associated with the instance, and the DNS record points to that Elastic IP.
2. Deploy the project as a CloudFormation stack. Enter the VPC, subnet, hosted zone, and DNS name parameters. Approve the IAM role creation if prompted.
3. Wait until the stack reaches `CREATE_COMPLETE`.
4. Open `http://<your-dns-name>` in a browser. DNS changes may take a few minutes to appear.
5. In your lab notes, record the stack name, DNS name, and the purpose of each resource.

### Success criteria

- The CloudFormation stack completes successfully.
- The DNS name resolves to the stack's Elastic IP.
- The page served by the EC2 instance is reachable over HTTP.
- The instance has no inbound SSH rule.

### Clean up

Delete the CloudFormation stack after testing. This releases the EC2 instance and Elastic IP and removes the DNS record created by the stack. Do not delete the training hosted zone; it may be shared by other students.

## Lab 2: Open and save an existing infrastructure template

### Goal

Bring an existing CloudFormation stack template into Infrastructure Composer, inspect its resources on the canvas, and save a local copy.

> Infrastructure Composer imports a **template**, not a live inventory of your AWS account. It does not automatically discover arbitrary resources. Saving the template saves the infrastructure description; it does not change or take ownership of the running stack.

### 1. Get a template for a stack you are allowed to inspect

1. In the AWS CloudFormation console, select a training stack that you own or have permission to use.
2. Open its **Template** tab and copy the template.
3. Paste it into a local file ending in `.yaml` or `.json`, then save the file.

If you do not have an existing stack, use this repository's [`template.yaml`](./template.yaml) as an import-and-save exercise. It describes EC2 and RDS resources; **do not deploy it for this lab**, because RDS can incur ongoing charges.

### 2. Import and save it in Composer

1. In Infrastructure Composer, choose **Create project** to open a canvas.
2. Choose **Menu** > **Open** > **Template file**, select the file you saved, and open it.
3. Explore the generated architecture. Select several resources and identify their properties and connections.
4. Make one small, non-disruptive change for practice, such as adding a tag in the template editor.
5. Choose **Menu** > **Save** > **Save template file**, then save the updated template under a new filename. Keep the original unchanged.
6. Reopen the saved copy in Composer and confirm that the resources and your change are present.

### Success criteria

- The existing template is visible as a resource diagram in Composer.
- A new local template file is saved and can be reopened.
- You can explain the difference between saving a template and updating a deployed CloudFormation stack.

Do not deploy the edited template or update the original stack unless your instructor explicitly asks you to. Importing resources that are not already managed by CloudFormation is a separate CloudFormation resource-import workflow.

## Further reading

- [Import an existing template in Infrastructure Composer](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-project-import-template.html)
- [Save a template in Infrastructure Composer](https://docs.aws.amazon.com/infrastructure-composer/latest/dg/using-composer-project-save-template.html)
- [Import existing resources into a CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import-existing-stack.html)
