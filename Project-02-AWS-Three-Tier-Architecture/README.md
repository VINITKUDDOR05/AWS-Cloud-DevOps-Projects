# Project 02: AWS Three-Tier Architecture

## Project Overview

This project demonstrates the design, deployment, and configuration of a three-tier cloud architecture using Amazon Web Services (AWS).

The infrastructure consists of three separate layers: Web Tier, Application Tier, and Database Tier.

The Web Tier uses Amazon EC2 instances running Nginx to handle incoming web requests. An Application Load Balancer distributes traffic to the web servers. The Application Tier consists of private EC2 instances running a Python Flask application, while the Database Tier uses Amazon RDS for MySQL to store application data.

AWS Systems Manager was configured for secure instance management, and Amazon CloudWatch was used to monitor infrastructure performance through dashboards and alarms.

The complete infrastructure was implemented and tested successfully.

## Project Information

| Detail | Description |
|---|---|
| Project Number | 02 |
| Project Category | Cloud Infrastructure and Application Deployment |
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |
| VPC Name | three-tier-vpc |
| Load Balancer | three-tier-alb |
| Database | Amazon RDS for MySQL |
| Application Framework | Python Flask |
| Web Server | Nginx |
| Operating System | Amazon Linux 2023 |
| Project Status | Successfully Completed |

## Project Objectives

- Design and configure a custom Amazon VPC.
- Create public and private subnet configurations.
- Deploy web servers using Amazon EC2 and Nginx.
- Configure an Application Load Balancer.
- Deploy Flask application servers in private subnets.
- Configure Amazon RDS for MySQL.
- Establish secure communication between application and database tiers.
- Configure IAM roles and security groups.
- Enable AWS Systems Manager for EC2 management.
- Configure VPC endpoints for private AWS service connectivity.
- Create CloudWatch dashboards and monitoring alarms.
- Test application health and database connectivity.

## AWS Services and Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon VPC | Isolated cloud networking |
| Amazon EC2 | Web and application server hosting |
| Application Load Balancer | Incoming traffic distribution |
| Amazon RDS for MySQL | Relational database management |
| AWS IAM | Access and permissions management |
| AWS Systems Manager | Secure EC2 instance management |
| VPC Endpoints | Private connectivity to AWS services |
| Amazon CloudWatch | Infrastructure monitoring and alarms |
| Amazon S3 | Storage for application dependencies |
| Amazon Linux 2023 | Server operating system |
| Nginx | Web server and reverse proxy |
| Python | Application programming language |
| Flask | Backend application framework |
| PyMySQL | Python and MySQL connectivity |

## Architecture

The project follows a three-tier architecture:

1. **Web Tier:** EC2 instances running Nginx handle incoming requests.
2. **Application Tier:** Private EC2 instances run the Python Flask application.
3. **Database Tier:** Amazon RDS for MySQL stores application data.

### Request Flow

1. User sends an HTTP request.
2. Application Load Balancer receives the request.
3. Traffic is distributed to the web-tier EC2 instances.
4. Nginx forwards the request to the Flask application.
5. Flask processes the request and communicates with Amazon RDS.
6. RDS returns the requested database records.
7. Flask generates the response and sends it back to the user through the web tier.

### Architecture Diagram

![AWS Three-Tier Architecture](architecture/architecture-diagram.png)

## Implementation Details

### 1. VPC and Networking Configuration

Created a dedicated VPC named `three-tier-vpc` with CIDR block `10.0.0.0/16`.

Configured the required public and private subnet architecture to separate internet-facing resources from internal application and database resources.

### 2. Web Tier Deployment

Deployed two EC2 web server instances and installed Nginx.

Configured the web tier to receive requests through the Application Load Balancer and forward them to the application tier.

### 3. Application Load Balancer

Created an Application Load Balancer named `three-tier-alb`.

Configured listeners and target groups to distribute incoming application traffic across the web-tier instances.

### 4. Application Tier Deployment

Deployed two private EC2 application servers using Amazon Linux 2023.

Installed Python, Flask, and the required application dependencies.

Configured the Flask application to run as a systemd service named `three-tier-app.service` on port `8080`.

### 5. Database Tier Configuration

Created an Amazon RDS for MySQL database instance named `database-1`.

Configured the database in private subnets and established database access from the application tier through security group rules.

Database name: `threetierdb`

### 6. Application and Database Integration

Integrated the Flask application with Amazon RDS using the PyMySQL library.

Implemented the following application endpoints:

- `/health` – Checks application health.
- `/employees` – Retrieves employee records from the database.

### 7. IAM and Security Configuration

Created and configured the EC2 IAM role `ThreeTierEC2SSMRole`.

Configured security groups to control communication between the web, application, and database tiers.

Restricted database access to the application security group on TCP port 3306.

### 8. AWS Systems Manager

Configured AWS Systems Manager for secure EC2 instance management.

Created the required Systems Manager VPC endpoints and an S3 Gateway Endpoint to support private AWS service connectivity.

### 9. CloudWatch Monitoring

Created an Amazon CloudWatch dashboard and configured monitoring alarms.

Reviewed infrastructure metrics to gain visibility into EC2, RDS, and load balancer resources.

## Testing and Validation

The following components were tested successfully:

| Test Case | Result |
|---|---|
| VPC and subnet configuration | Successful |
| Web EC2 deployment | Successful |
| Nginx configuration | Successful |
| Application Load Balancer | Successful |
| Private application EC2 deployment | Successful |
| Flask application service | Successful |
| Application health endpoint | Successful |
| RDS MySQL connectivity | Successful |
| Employees database endpoint | Successful |
| Systems Manager configuration | Successful |
| CloudWatch dashboard | Created successfully |
| CloudWatch alarms | Configured successfully |

### Application Health Check

Endpoint:

`/health`

Response:

```json
{
  "status": "Application running"
}
```

### Application Service Validation

Command used:

```bash
sudo systemctl status three-tier-app --no-pager
```

The service was verified as active and running.

## Screenshots

Implementation evidence is available in the `screenshots/` directory.

The screenshots include:

- VPC Resource Map
- EC2 web and application instances
- Nginx configuration
- Application Load Balancer
- RDS database configuration
- Flask application health response
- Employees database output
- IAM roles and security groups
- Systems Manager managed instances and VPC endpoints
- CloudWatch dashboard and alarms

## Key Learning Outcomes

- Designing multi-tier cloud architectures.
- Configuring Amazon VPC and subnet networking.
- Deploying and managing EC2 instances.
- Configuring Nginx and reverse proxy functionality.
- Implementing Application Load Balancing.
- Deploying Python Flask applications.
- Integrating applications with Amazon RDS.
- Managing IAM roles and security groups.
- Configuring AWS Systems Manager.
- Working with VPC endpoints.
- Monitoring AWS resources using CloudWatch.
- Troubleshooting cloud infrastructure and application connectivity.

## Security Considerations and Future Improvements

Potential improvements for a production environment include:

- Configure HTTPS using AWS Certificate Manager.
- Store database credentials using AWS Secrets Manager.
- Enable encryption for database and storage resources.
- Configure Multi-AZ RDS deployment.
- Implement automated backups and recovery.
- Apply least-privilege IAM permissions.
- Configure additional CloudWatch alarms and notifications.
- Consider AWS WAF for web application protection.

## Conclusion

This project provided practical experience in designing, deploying, and managing a three-tier cloud architecture using Amazon Web Services.

The integration of Amazon VPC, EC2, Application Load Balancer, RDS, IAM, Systems Manager, and CloudWatch demonstrated how different AWS services work together to support a structured cloud application.

The successful implementation strengthened my practical knowledge of AWS Cloud Engineering, networking, application deployment, database integration, security, and infrastructure monitoring.

---

**Prepared by:** Vinit Kuddor  
**Project:** AWS Three-Tier Architecture  
**Project Number:** 02  
**Cloud Platform:** Amazon Web Services (AWS)  
**AWS Region:** ap-south-1  
**Status:** Successfully Completed