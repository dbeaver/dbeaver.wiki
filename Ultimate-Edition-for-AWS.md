<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Ultimate Edition for AWS features](#ultimate-edition-for-aws-features)
- [Subscription model](#subscription-model)
- [Installation and access](#installation-and-access)
- [Supported databases](#supported-databases)
<!-- END doctoc -->


[DBeaver Ultimate Edition for AWS](https://dbeaver.com/dbeaver-ultimate/) is built for companies that already run on AWS
and want a desktop-grade toolset for managing data and cloud services in that environment. It’s based on
the [Ultimate Edition](Ultimate-Edition) and adds AWS-focused capabilities for working with cloud databases,
cloud resources, and Kafka streams. You get the same familiar desktop workflow, but packaged for AWS infrastructure.
It’s distributed through AWS Marketplace, so you can deploy it in your AWS account and connect to it over RDP.

> **Note**: DBeaver Ultimate for AWS is designed for individual use only.

<div></div>

> When you deploy DBeaver Ultimate for AWS from AWS Marketplace, AWS authentication for the built-in cloud integrations
> is already configured on the instance. You don’t need to enter access keys manually - you can start working right away
> after you connect.

## Ultimate Edition for AWS features

DBeaver Ultimate for AWS includes all features from the [Ultimate Edition](Ultimate-Edition#ultimate-edition-features).

## Subscription model

DBeaver Ultimate for AWS is distributed through the AWS Marketplace and billed directly by AWS. You don’t purchase a
separate license key from DBeaver - subscription, activation, and billing are handled within your AWS account.

## Installation and access

DBeaver Ultimate for AWS is delivered as a preconfigured AMI. You don’t install it manually - you launch an EC2 instance
based on the selected image in AWS Marketplace.

> Two deployment variants are available:
> 
> - [Windows-based image](https://aws.amazon.com/marketplace/pp/prodview-22kb7symw6ch4)
> - [Linux-based image](https://aws.amazon.com/marketplace/pp/prodview-vkcswkjbpkqp4)

Deployment flow is standard:

1. Subscribe to the product in AWS Marketplace.
2. Continue to configuration.
3. Choose region, instance type, key pair, and network settings.
4. Launch the EC2 instance.

After the instance is running, connect to it using a Remote Desktop Protocol. DBeaver Ultimate is
preinstalled on the image and ready to use after login.

## Supported databases

For a list of supported databases, see [Ultimate Edition - Supported databases](Ultimate-Edition#supported-databases).