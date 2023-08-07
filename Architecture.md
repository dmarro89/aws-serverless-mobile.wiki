# Project Architecture
## Introduction
This document provides an overview of the architecture of the project, which leverages serverless technologies on AWS. The architecture is designed for a mobile application built using React Native. All the infrastructure is provisioned using Terraform, and the core components include AWS Lambda, API Gateway, DynamoDB, and S3.

Architecture Overview
![](https://docs.aws.amazon.com/images/whitepapers/latest/microservices-on-aws/images/serverless-microservice-using-lambda.png)
The project architecture for the React Native mobile application consists of the following key components:

Frontend: The mobile application's user interface developed using React Native, allowing users to interact with the application and make API requests.

API Gateway: Serves as the entry point for mobile app requests and forwards them to the appropriate AWS Lambda function.

AWS Lambda: The microservice of the architecture is implemented as a separate Lambda function. The function is written in Typescript and is responsible for specific business logic and deployed using Terraform.

DynamoDB: A NoSQL database provided by AWS, used for storing and retrieving data required by our Lambda functions. It ensures high scalability and low-latency performance.

S3: Amazon Simple Storage Service (S3) is utilized for storing the TypeScript code of our Lambda functions, enabling easy deployment and versioning.

## Architecture Diagram

Workflow
![](https://cdn-0.plantuml.com/plantuml/png/PP71QiCm44Jl-eeXv_G7V2X9CPH22w6bzBoHDwd0NgdIck2_hnob5avlcjt7pZ3Q9QMeuz0RikeZFXD74_B8MHT859itVtGzOn_21fHGP5PhQdzumJCfNsYwObdVv1ttzO5N6euTNR7oN27j93JuzicOEGiU7gjbWtV-6JcfMKRpldfLeCvcejZahH-L4Gi3zR0-Hax1I-VaVCDm6iMgysAApWUMK0qEqLjEwU_85awK8rd5nUdt0iAT8CmTTrkSMJAXZ6ALU3dyBtpPhzBV5r2GTGDpKmrQbq9FKsLsB5t-sby0)

The user interacts with the React Native mobile application, sending requests to the API Gateway.

The API Gateway routes the requests to the corresponding AWS Lambda function based on the endpoint configuration.

The Lambda function processes the request, interacts with the DynamoDB database if needed, and generates a response.

The React Native app receives the response and presents it to the user.