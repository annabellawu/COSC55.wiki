Following the plan laid out in Milestone 2: System Build Plan, we will be deploying and testing the functionality of a cloud environment for our organization

# Deployment

### AMI Template Configuration
- We were able to successfully set up a public webpage hosted by the ubuntu AMI rather than the redhat one. This is what the public webpage looks like, and we were able to download all the necessary software to ensure that our webpage is reactive and adaptable.
- On our webpage we have a clickable link that takes users to the s3 bucket that we set up which contains the information that we are looking to (in the future) restrict access to.
<img width="1512" alt="Screenshot 2024-08-21 at 9 15 10 PM" src="https://github.com/user-attachments/assets/aa4ff276-d28d-4884-b160-02ce85acf146">

### Private Instance Configuration
- We successfully set up a private instance hosted on our private subnet through which we can upload documents to the s3 bucket.
- To ensure administrative access only, we made sure only one IP could ssh into the instance and did not create a publicly accessible IP address for the instance.
<img width="1208" alt="Screenshot 2024-08-21 at 9 30 46 PM" src="https://github.com/user-attachments/assets/7ee4c4f5-a0e1-4724-a40d-adc0ade1babc">
- In order to access our private instance through ssh, we created a third instance to serve as our Bastion Host. This server is hosted on the public subnet of our VPC and has a publicly available IP address and allows us to access our private instance since we can only access it from within the VPC network.
<img width="1239" alt="Screenshot 2024-08-21 at 10 19 29 PM" src="https://github.com/user-attachments/assets/68c9e5ad-484e-49a8-a448-ca0b34241f8e">

### SSH Key Configuration
- To manage the public webpage, we created a new master key which we will store on our computers and may use to ssh into the public webpage. This picture shows a successful ssh into the public ubuntu server
<img width="423" alt="Screenshot 2024-08-19 at 11 20 09 PM" src="https://github.com/user-attachments/assets/98ea0fe5-046c-4a77-a01a-228b620bc102">

### S3 Bucket Configuration
- To hold important company documents we set up an S3 bucket and added a variety of documents
- Currently, the bucket is publicly accessible, meaning that anyone can download or upload documents to the bucket, for the next step in our project we will be looking to restrict these actions.
<img width="827" alt="Screenshot 2024-08-21 at 9 22 58 PM" src="https://github.com/user-attachments/assets/5b7d2023-cfb1-47a7-b27e-a85f3c8e3d0a">

### Network Configuration: Creation of VPC & Subnets
- We set up a VPC to house all of our subnets and instances related to this project. You can find the details of the VPC configuration below. 
<img width="1009" alt="Screenshot 2024-08-19 at 11 25 13 PM" src="https://github.com/user-attachments/assets/6762702d-8458-4dc0-b152-7f5da4e64255">

- Within our VPC, we set up two separate subnets - one public and one private - and also created an s3 bucket to hold the company's important documents and information.

- Below you can find a resource map of the different AWS services we utilized. We set up a route from the public internet to our public subnet to ensure that it is accessible from the internet. Similarly, we set up a route from our private subnet to the s3 bucket to ensure that users can input data from the private network into the confidential s3 bucket.
  - In order to do this we set up an s3 VPC endpoint and added a route from our private subnet targetted at that endpoint so it could access s3 privately
  - We also set up an internet gateway and ensured that within the route table of our public subnet, there was a route for 0.0.0.0/0 pointing to that Gateway to ensure that it can get to the public internet
<img width="1217" alt="Screenshot 2024-08-19 at 11 21 06 PM" src="https://github.com/user-attachments/assets/4e826361-4f14-4f4d-b6f4-e701b1e91db7">


### Creation of Security Groups
- In terms of security groups, we set up a security group for the public ubuntu webpage to ensure that users from anywhere could access the page both on https as well as ssh. We envision a set up where anyone can ssh into the page and download content, but users may not actually upload documents to the s3 bucket through this public instance.
<img width="1082" alt="Screenshot 2024-08-19 at 11 31 05 PM" src="https://github.com/user-attachments/assets/7c4813d6-7704-47ab-b270-c41c1d91a0e5">
- For our private instance, we made a security group allowing ssh access to only one specific IP. This IP corresponds to that of a Bastion host which is a public server hosted on our VPN which allows us to access the private server, since access is restricted to access from within our VPC.
<img width="1228" alt="Screenshot 2024-08-21 at 10 16 14 PM" src="https://github.com/user-attachments/assets/fbe0e1c1-b807-49e9-9ec6-07dd9a96326b">


# Testing
- In terms of testing, the main things we are looking for are:
1. Are all the instances up and running?
We were able to confirm that all of our services were up and running by confirming either "running" or "available" status on the various dashboards across our AWS platform. 
<img width="1115" alt="Screenshot 2024-08-19 at 11 39 05 PM" src="https://github.com/user-attachments/assets/3756fcd2-38cb-4061-bb64-ab918881c03d">
<img width="1217" alt="Screenshot 2024-08-19 at 11 21 06 PM" src="https://github.com/user-attachments/assets/139b9a49-105d-45f5-846a-b38f95cdf2f7">
<img width="1091" alt="Screenshot 2024-08-19 at 11 41 01 PM" src="https://github.com/user-attachments/assets/ad163e8e-c24a-4055-8e9a-68812227ab3b">

2. Are the services communicating with each other and are we able to access the s3 bucket from our other instances?
Checking communication across our services is probably the most important test of our environment. 
- In order to fully test this, I started by visitng our public webpage and tried to open a file from the s3 bucket. This would test whether the s3 bucket is communicating with the public subnet and also if the public subnet is communicating with the public internet.
  - This image shows me successfully accessing the first test image through the public webpage. 
<img width="1512" alt="Screenshot 2024-08-21 at 9 25 51 PM" src="https://github.com/user-attachments/assets/93a57fb0-ab39-4020-af85-e244a09adff9">

- Next, I attempted to download a file from the s3 bucket onto my local computer, which was successful.
<img width="770" alt="Screenshot 2024-08-21 at 10 11 39 PM" src="https://github.com/user-attachments/assets/5f813d99-0e84-4d8b-9c14-ca26cfec1e03">

- Finally, I attempted to upload a file from my local computer into the s3 bucket, which was also successful.
<img width="771" alt="Screenshot 2024-08-21 at 10 11 46 PM" src="https://github.com/user-attachments/assets/8c76ae70-a7a2-49ed-b7a7-7d4e2aee3900">
<img width="1165" alt="Screenshot 2024-08-21 at 10 15 06 PM" src="https://github.com/user-attachments/assets/92d0c5af-95b3-4564-856a-a7194bd6e951">

- Our tests confirmed that our s3 bucket is publicly accessible and editable by all parties. 

### Next Steps:
- For the next part of our project, we will be focusing on restricting access to different bucket items and modifying permissions and policies so that only certain users can edit the s3 buckets

