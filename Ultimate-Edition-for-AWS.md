<!-- frontmatter client=Desktop -->
<!-- META products: [CE, LE, EE, UE] -->
<!-- START doctoc -->
#### Table of contents
- [Ultimate Edition for AWS features](#ultimate-edition-for-aws-features)
- [Subscription model](#subscription-model)
- [Installation and access](#installation-and-access)
  - [CData drivers](#cdata-drivers)
- [Supported databases](#supported-databases)
<!-- END doctoc -->


[DBeaver Ultimate Edition for AWS](https://dbeaver.com/dbeaver-ultimate/) is built for companies that already run on AWS
and want a desktop-grade toolset for managing data and cloud services in that environment. It’s based on
the [Ultimate Edition](Ultimate-Edition) and adds AWS-focused capabilities for working with cloud databases,
cloud resources, and Kafka streams. You get the same familiar desktop workflow, but packaged for AWS infrastructure.
It’s distributed through AWS Marketplace, so you can deploy it in your AWS account and connect to it over RDP.

> **Note**: DBeaver Ultimate for AWS is designed for individual use only.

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

Two deployment variants are available:

- [Windows-based image](https://aws.amazon.com/marketplace/pp/prodview-22kb7symw6ch4)
- [Linux-based image](https://aws.amazon.com/marketplace/pp/prodview-vkcswkjbpkqp4)

> For information on deployment, see [Set up Ultimate edition in AWS](DBeaver-Ultimate-Deployment-in-AWS).

### CData drivers

Use CData JDBC drivers to connect to business applications such as HubSpot, Salesforce, and QuickBooks from DBeaver.
Browse the [CData JDBC driver catalog](https://www.cdata.com/jdbc/) for available data sources.

CData drivers are commercial products. You can start a 30-day trial or activate a purchased driver license.

> For information on enabling drivers, setting up connections, and purchasing or activating licenses, see the
> [CData drivers guide](CData-Drivers).

## Supported databases

For a list of supported databases, see [Ultimate Edition - Supported databases](Ultimate-Edition#supported-databases).