# Project 03: Serverless Contact Form Using AWS

## Project Overview

This project demonstrates the development and deployment of a serverless contact form application using Amazon Web Services (AWS).

The frontend of the application is hosted using Amazon S3 Static Website Hosting. Amazon API Gateway provides an HTTP endpoint to receive form submissions and invoke an AWS Lambda function.

The Lambda function, developed using Python and Boto3, processes incoming contact form data and stores the submitted information in Amazon DynamoDB.

This architecture eliminates the need to manage dedicated backend servers and demonstrates how AWS serverless services can work together to build a cloud-based application.

The application was successfully deployed and tested, and contact form submissions were verified.

## Project Information

| Detail | Description |
|---|---|
| Project Number | 03 |
| Project Category | Serverless Application Development |
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |
| Frontend Hosting | Amazon S3 |
| API Service | Amazon API Gateway |
| Backend | AWS Lambda |
| Database | Amazon DynamoDB |
| Programming Language | Python |
| Project Status | Successfully Completed |

## Project Objectives

- Create a contact form frontend using HTML, CSS, and JavaScript.
- Host the frontend using Amazon S3 Static Website Hosting.
- Create an API endpoint using Amazon API Gateway.
- Develop a Python-based AWS Lambda function.
- Process contact form submissions using Lambda.
- Store submitted contact information in Amazon DynamoDB.
- Configure IAM permissions for AWS service communication.
- Test the complete serverless application.
- Verify successful form submission and database storage.

## AWS Services and Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon S3 | Static website hosting |
| Amazon API Gateway | HTTP API endpoint |
| AWS Lambda | Serverless backend processing |
| Amazon DynamoDB | Contact form data storage |
| AWS IAM | Access and permissions management |
| Amazon CloudWatch | Lambda logs and monitoring |
| Python | Backend programming language |
| Boto3 | AWS SDK for Python |
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Form interaction and API requests |

## Architecture

The application follows a serverless architecture in which AWS managed services handle frontend hosting, API requests, backend execution, and data storage.

### Request Flow

1. A user opens the contact form hosted on Amazon S3.
2. The user enters contact information and submits the form.
3. JavaScript sends the submitted data to the API Gateway endpoint.
4. API Gateway invokes the configured AWS Lambda function.
5. Lambda processes the incoming request using Python and Boto3.
6. The function stores the contact information in Amazon DynamoDB.
7. Lambda returns a response to API Gateway.
8. The frontend displays the submission result to the user.

### Architecture Diagram

![AWS Serverless Contact Form Architecture](architecture/architecture-diagram.png)

## Implementation Details

### 1. Amazon S3 Frontend Hosting

Created an Amazon S3 bucket named `vinit-serverless-contact-form`.

Enabled static website hosting and uploaded the frontend website files.

The S3 website endpoint was used to access the deployed contact form.

### 2. Frontend Development

Created the contact form interface using HTML, CSS, and JavaScript.

The frontend allows users to enter their contact details and submit information through the API endpoint.

### 3. Amazon API Gateway Configuration

Created an API using Amazon API Gateway to receive HTTP requests from the frontend.

Configured the API integration with the AWS Lambda backend function.

The API endpoint was tested to verify communication with the backend.

### 4. AWS Lambda Backend

Created a Python-based Lambda function to process contact form submissions.

Used Boto3 to communicate with Amazon DynamoDB.

The Lambda function receives the submitted information, processes the request, and stores the contact data.

### 5. Amazon DynamoDB Configuration

Created an Amazon DynamoDB table to store contact form submissions.

Configured the Lambda function with the required permissions to write submitted data to the DynamoDB table.

### 6. IAM Permissions Configuration

Configured IAM permissions to allow the Lambda function to access the required AWS resources.

The permissions were configured to support communication between Lambda and DynamoDB.

### 7. CloudWatch Monitoring

Used Amazon CloudWatch to review Lambda execution logs and monitor backend activity.

CloudWatch logs helped verify function execution and troubleshoot application behavior.

### 8. Application Deployment and Testing

Deployed the frontend on Amazon S3 and connected it to the API Gateway endpoint.

Tested the contact form by submitting sample information through the website.

The application returned a successful submission response, and the submitted information was stored in DynamoDB.

## Testing and Validation

The following components were tested successfully:

| Test Case | Expected Result | Result |
|---|---|---|
| S3 website hosting | Frontend accessible | Successful |
| Contact form loading | Form displayed correctly | Successful |
| Form submission | Data sent to API | Successful |
| API Gateway integration | Lambda invoked | Successful |
| Lambda execution | Request processed | Successful |
| DynamoDB integration | Contact data stored | Successful |
| Submission response | Success message displayed | Successful |
| CloudWatch logs | Execution logs available | Successful |

### Successful Website Deployment

The frontend was accessed using the S3 website endpoint:

[Open Serverless Contact Form](http://vinit-serverless-contact-form.s3-website.ap-south-1.amazonaws.com)

### Form Submission Validation

The contact form was submitted successfully, and the application displayed a successful submission message.

The backend processed the request and stored the submitted information in DynamoDB.

## Screenshots

Implementation evidence is available in the `screenshots/` directory.

The screenshots include:

- S3 bucket configuration
- Static website hosting settings
- Uploaded frontend files
- API Gateway configuration
- API endpoint details
- Lambda function configuration
- Lambda execution logs
- DynamoDB table and stored records
- Successful contact form submission

## Key Learning Outcomes

- Understanding serverless architecture.
- Hosting frontend applications using Amazon S3.
- Creating HTTP APIs using Amazon API Gateway.
- Developing serverless backend functions using AWS Lambda.
- Writing Python functions using Boto3.
- Integrating Lambda with Amazon DynamoDB.
- Configuring IAM roles and permissions.
- Monitoring Lambda execution using CloudWatch.
- Understanding API request and response flow.
- Deploying and testing serverless applications.

## Security Considerations and Future Improvements

Potential improvements for a production environment include:

- Configure HTTPS and a custom domain.
- Implement input validation and sanitization.
- Add CAPTCHA or other bot protection.
- Apply least-privilege IAM permissions.
- Configure API throttling and request validation.
- Enable appropriate logging and monitoring.
- Consider AWS WAF for additional API protection.
- Configure data retention and backup policies.

## Conclusion

This project provided practical experience in building and deploying a serverless application using Amazon Web Services.

The integration of Amazon S3, API Gateway, AWS Lambda, and DynamoDB demonstrated how serverless services can work together to create a functional contact form without managing dedicated backend servers.

The successful deployment and testing strengthened my practical knowledge of AWS serverless computing, API integration, Python development, database management, and cloud application deployment.

---

**Prepared by:** Vinit Kuddor  
**Project:** Serverless Contact Form Using AWS  
**Project Number:** 03  
**Cloud Platform:** Amazon Web Services (AWS)  
**AWS Region:** ap-south-1  
**Status:** Successfully Completed