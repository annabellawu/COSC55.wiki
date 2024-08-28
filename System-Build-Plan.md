The following page will lay out our detailed plan for how we will set up a cloud computing environment that highlights the use of the AWS Key Management Service in securing and encrypting data across various AWS services

Our initial idea was as follows, but the trajectory of our project has since been modified after consulting with TAs and the professor

## 1. AMI Template Configuration:
* We will use template Red Hat AMI to host EC2 web server
  * We have experience creating an interactive web server using this template
  * We are confident that this will provide a stable and secure environment where we can safely interact with and send information to employees
* Customize AMI to fit our needs
  * Base configuration
    * To fit the needs of our test environment, we will be using a micro instance with at least 10GB of storage since this webpage mainly needs to store temporary files and webpage software/code
  * Additional Software
    * We will install Apache on this server since this is a web-based application which will need to handle https requests from employees

## 2. SSH Key Configuration:
* Instance Key Pair
  * We will generate new pair of SSH keys specifically for accessing our redhat EC2 instance
  * We will restrict access to the key to authorized personnel only (in our case, us) and store the private key in a secure location on our devices
  * Associating our redhat EC2 instance with the new key pair will ensure SSH access for the administrators, us
  * We will also modify the SSH configuration on EC2 instances to disable root login and enforce
* Key Rotation:
  * In a real life environment, we would also implement a key rotation policy to reduce the risk of a data breach and compromising keys

## 3. Networking Configuration:
* VPC Setup:
  * Create a new VPC to house both public and private subnets
  * We'll choose a CIDR block with enough IPs yo accommodate our required resources, probably '.../16'
* Subnet Setup:
  * Private subnet:
    * Create a private subnet that will house sensitive resources such as databases and storage buckets which we want isolated from the public internet access
  * Public subnet:
    * Create a public subnet that will host the web server for employees to interact with from the internet

## 4. Security Group Configuration:
* Public subnet:
  * We will create a security group for the redhat instance which allows inbound HTTP/HTTPS traffic and SSH access from a specific IP range (company administrator)
  * Inbound:
    * Allow all inbound traffic on port 80 & 443
    * Restrict inbound traffic on port 22 to specific IP range
  * Outbound:
    * Allow all outbound traffic to ensure that we are constantly updating the webpage and transmitting the calls to our other services
* Private subnet: 
  * For resources such as the RDS and S3 buckets, we will restrict outbound and inbound traffic to only the EC2 instance and other services inside our VPC and users from specific IAM roles
  * Inbound:
    * Restrict to allow only the EC2 instance to connect from the public subnet on the appropriate port
  * Outbound:
    * Allow outbound traffic to the internet for updates if required
    * Maybe create a VPC endpoint for S3 bucket to make sure traffic is contained within our AWS network

## 5. IAM Configuration
* Define IAM roles
  *  Redhat Instance Role:
    * Grant permission to access KMS encryption and decryption
    * Grant permission to put and retrieve objects in the S3 bucket
    * Attach IAM role to the instance when launching
  * S3 Bucket Role:
    * Grant permission to use the KMS key for encrypting objects in the bucket
  * RDS Role:
    * Grant permission to encrypt and decrypt data
* Access Controls
  * To protect access to our KMS keys and ensure that only certain services and employees can perform encryption and decryption, we will define and attach custom KMS policies
  * Our goal if for the IAM policies and roles to control who can access and manage KMS keys 
  * We are also considering utilizing Cloud trail to monitor access to the KMS keys 

## 6. KMS Configuration
* Creating KMS Keys
  * Create Customer Master Keys (CMK) in KMS for encrypting data in S3 buckets and EC2 instance
  * We will use symmetric keys to encrypt our information
  * We will ensure that only specific IAM users can encrypt and decrypt information by controlling access to the KMS keys created

[Our Diagram:](https://github.com/annabellawu/COSC55/blob/80b31d6391aab0fb4798d0201e4c9c48210d6638/COSC%2055_%20Milestone%202.drawio)

![COSC 55_ Milestone 2](https://github.com/user-attachments/assets/cd156eb6-7ca5-40b8-8409-a56d4ea13c66)

# Our new plan

## 1. Public Instance Creation 
* We will use an Ubuntu AMI due to its usability and efficiency
  * The instance will be deployed in the public subnet of our VPC, which is configured to have internet access via an internet gateway.
  * A security group will be created to allow inbound HTTP/HTTPS traffic on ports 80 and 443, as well as SSH access on port 22. This ensures that the webpage is accessible to users and can be managed remotely.
  * Hosting the public instance in a public subnet allows it to be accessible from anywhere on the internet, which is necessary for users to view the webpage. 
## 2. HTML Website Configuration
* Apache will be installed on the public instance for use in the HTML files
  * The webpage will include a clickable link that directs users to the S3 bucket. This link will eventually be subject to access controls as the project evolves.
  * A basic HTML webpage will be created, with design elements like links
## 3. Private Instance Creation
* We will use Ubuntu AMI within a private subnet of the same VPC
  * This instance will handle sensitive operations, such as uploading documents to the S3 bucket, and will be accessible only via a Bastion host.
  * Deploying the instance in a private subnet ensures that it is isolated from the public internet, reducing the risk of unauthorized access.
  * Restricting SSH access increases security by ensuring that only authorized users within the VPC can manage the instance.
## 4. S3 Bucket Creation
* S3 bucket will be created to store important company documents. Initially, this bucket will be publicly accessible, but access controls will be implemented in subsequent phases.
  * Bucket will be configured to allow public access for testing purposes, with future plans to restrict access.
  * Documents will be uploaded to the bucket to simulate real-world use cases.
  * S3 bucket’s accessibility will be tested to ensure that documents can be uploaded as expected
## 5. Modification and Implementation of Access Controls and Permissions
* Access controls and permissions will be established to secure the cloud environment. This includes restricting access to the S3 bucket, ensuring that only authorized users can manage the instances, and securing the Bastion host.
  * this will primarily be done through bucket policies, as our student accounts restrict the usage of IAM roles. 
## 6. Networking Configuration:
* VPC Setup:
  * Create a new VPC to house both public and private subnets
  * We'll choose a CIDR block with enough IPs yo accommodate our required resources, probably '.../16'
* Subnet Setup:
  * Private subnet:
    * Create a private subnet that will house sensitive resources such as databases and storage buckets which we want isolated from the public internet access
  * Public subnet:
    * Create a public subnet that will host the web server for employees to interact with from the internet

## 7. Security Group Configuration:
* Public subnet:
  * We will create a security group for the redhat instance which allows inbound HTTP/HTTPS traffic and SSH access from a specific IP range (company administrator)
  * Inbound:
    * Allow all inbound traffic on port 80 & 443
    * Restrict inbound traffic on port 22 to specific IP range
  * Outbound:
    * Allow all outbound traffic to ensure that we are constantly updating the webpage and transmitting the calls to our other services
* Private subnet: 
  * For resources such as the RDS and S3 buckets, we will restrict outbound and inbound traffic to only the EC2 instance and other services inside our VPC and users from specific IAM roles
  * Inbound:
    * Restrict to allow only the EC2 instance to connect from the public subnet on the appropriate port
  * Outbound:
    * Allow outbound traffic to the internet for updates if required
    * Maybe create a VPC endpoint for S3 bucket to make sure traffic is contained within our AWS network
