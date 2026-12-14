# Project 01: AWS Static Website Hosting Using Amazon S3

## Project Overview

This project demonstrates how to host and deploy a static website using Amazon Simple Storage Service (Amazon S3).

The website files were uploaded to an S3 bucket, and static website hosting was enabled to make the website accessible through the S3 website endpoint.

The project also involved configuring bucket permissions and deploying website files using the AWS Management Console and AWS CLI.

## Project Information

| Detail | Description |
|---|---|
| Project Number | 01 |
| Project Category | Cloud Infrastructure and Website Deployment |
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |
| S3 Bucket | `my-wikipedia-static-webpage` |
| Hosting Service | Amazon S3 Static Website Hosting |
| Deployment Method | AWS Management Console and AWS CLI |
| Project Status | Successfully Completed |

## Project Objectives

- Create and configure an Amazon S3 bucket.
- Enable static website hosting.
- Upload website files to Amazon S3.
- Configure bucket permissions for public website access.
- Deploy website files using AWS CLI.
- Test the website through the S3 website endpoint.

## AWS Services and Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon S3 | Static website hosting and file storage |
| AWS IAM | Access and permissions management |
| AWS CLI | Uploading and synchronizing website files |
| HTML | Website structure |
| CSS | Website styling |
| JavaScript | Website functionality |

## Website Files

The deployed website contains:

- `index.htm` – Main website page
- `error.html` – Custom error page
- `img.jpg` – Website image asset
- CSS and JavaScript – Embedded in the main HTML page

## Architecture

The project uses a simple static website hosting architecture:

1. Website files are prepared locally.
2. Files are uploaded to an Amazon S3 bucket.
3. Static website hosting is enabled.
4. Bucket permissions are configured to allow website access.
5. Visitors access the website through the S3 website endpoint.

### Architecture Diagram

![AWS S3 Static Website Hosting Architecture](architecture/architecture-diagram.png)

## Implementation

### 1. S3 Bucket Creation

Created an Amazon S3 bucket named `my-wikipedia-static-webpage` in the Mumbai region (`ap-south-1`).

### 2. Static Website Hosting

Enabled static website hosting and configured the index document and error document.

### 3. Website File Upload

Uploaded the website files, including the main HTML page, error page, and image asset.

### 4. Bucket Permissions

Configured the required bucket permissions to allow public read access to website objects.

### 5. AWS CLI Deployment

Used AWS CLI to upload and synchronize the local website files with the S3 bucket.

### 6. Website Testing

Accessed the S3 static website endpoint and verified that the website was deployed and accessible.

## Website Output

**Website URL:**

[Open the deployed website](http://my-wikipedia-static-webpage.s3-website.ap-south-1.amazonaws.com)

## Screenshots

Project implementation screenshots are available in the `screenshots/` directory.

The screenshots include:

- S3 bucket configuration
- Static website hosting settings
- Uploaded website files
- Bucket permissions
- AWS CLI deployment
- Final website output

## Key Learning Outcomes

- Understanding Amazon S3 and object storage.
- Hosting static websites using AWS.
- Configuring bucket policies and public access.
- Deploying files using AWS CLI.
- Understanding AWS website hosting endpoints.
- Learning basic cloud infrastructure deployment.

## Conclusion

This project provided practical experience in hosting and deploying a static website using Amazon S3.

It demonstrated how AWS storage services, website hosting configurations, access permissions, and AWS CLI can work together to publish a website on the cloud.

**Prepared by:** Vinit Kuddor  
**Project:** AWS Static Website Hosting Using Amazon S3  
**Project Number:** 01  
**Cloud Platform:** Amazon Web Services (AWS)