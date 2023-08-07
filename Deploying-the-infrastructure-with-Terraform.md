# Introduction
In the project, I have adopted the Infrastructure as Code (IAC) approach to automate the provisioning and management of the AWS resources that make up the architecture. Terraform has been leveraged to create, modify, and destroy the AWS infrastructure in a declarative and reproducible manner.

The main.tf file of the **terraform** folder is the primary Terraform configuration file for our AWS infrastructure deployment. It orchestrates the use of three modules:

**IAM Roles Module**: This module, defined in the "./iam_roles" directory, is responsible for creating IAM roles and policies required for the AWS resources. IAM roles define the necessary permissions and access control for AWS services like Lambda functions and API Gateway.

**Lambda Function Module**: The "./lambda_function" directory contains this module, which is focused on creating an AWS Lambda function. It defines the function's runtime environment, entry point, and deployment package. Additionally, it associates the Lambda function with the IAM roles created by the IAM Roles Module, ensuring the function has the required permissions.

**API Gateway Module**: Located in the "./api_gateway" directory, this module is dedicated to setting up an Amazon API Gateway. It configures the API Gateway to act as a front-end for our Lambda function, enabling the API Gateway to route incoming requests to the Lambda function for processing.

The final block of the main file creates an AWS DynamoDB table named "BOOKS." The table is configured with read and write capacity of 30 units each. It also defines an attribute named "id" with the data type "N" (number). The hash_key parameter specifies that "id" will be the primary key for the DynamoDB table.

Please take a look to the terraform folder and files to understand better the configuration.