# Solution Overview
# The problem:
For our project, we will be looking to address the insecurity of our company's current S3 bucket. At present, public users can read, download, insert, and delete content from our company's S3 bucket from their own computers. This presents a major risk to the security of our company's resources and data.
# The solution:
To fix this issue, we'll restrict bucket access so that only authorized users can deposit and delete content from the bucket. We want to preserve public read permissions so that public website users can still download content from the bucket onto their local computers. To do this, we will be implementing various bucket policies and VPC endpoint policies that restrict these abilities to company-specific users. We also plan on implementing CloudTrails so that we can monitor the activity in our S3 bucket and track the source of each bucket request.

# Solution Implementation
## Bucket Settings
- We started by restricting public access to our bucket to ensure that we could control who was accessing each resource and from where they were accessing it.
<img width="728" alt="Screenshot 2024-08-24 at 5 38 41 PM" src="https://github.com/user-attachments/assets/f80ae64d-e228-40d9-88c8-9922cd53e667">

## Bucket Policies
### Enabling public reading
- We started by allowing all public users to have read access to our website to ensure that anyone could download our content
<img width="306" alt="Screenshot 2024-08-24 at 5 39 45 PM" src="https://github.com/user-attachments/assets/a99d1028-9fd4-402f-a0fc-2b56c2254ffa">

### Enabling object creation & deletion through our private VPC endpoint
- Next, we granted put and delete permissions to users accessing our s3 bucket through the VPC endpoint we created, ensuring that only requests routed through our private network subnet could sucessfully upload objects to the bucket.
<img width="320" alt="Screenshot 2024-08-24 at 5 41 04 PM" src="https://github.com/user-attachments/assets/99730744-d4eb-48a3-8cc3-4783fc3f13a8">
<img width="341" alt="Screenshot 2024-08-27 at 3 25 12 PM" src="https://github.com/user-attachments/assets/99003b08-af35-4689-9917-590ff04b569f">

### Denying object creation from external sources
- To future solidify these security measures, we denied these permissions to anyone accessing the bucket though a different route.
<img width="315" alt="Screenshot 2024-08-24 at 5 42 01 PM" src="https://github.com/user-attachments/assets/a335849b-248d-40c6-bf38-7f677eceae9e">
<img width="326" alt="Screenshot 2024-08-27 at 3 26 06 PM" src="https://github.com/user-attachments/assets/dd9638d1-b378-4c36-8952-7818bffbf6c9">

### VPC Endpoint Policies
- Finally, to enforce our access controls at the application level, we added VPC endpoint policies to control which actions would be allowed through this endpoint.
<img width="582" alt="Screenshot 2024-08-26 at 10 21 23 PM" src="https://github.com/user-attachments/assets/0542d449-0284-4932-8768-d0c7d54eb935">

## Results
- Uploading & deleting content through a private endpoint
  - After changing permissions, we were able to successfully upload content to our s3 bucket through our private ubuntu instance.
    <img width="570" alt="Successful upload" src="https://github.com/user-attachments/assets/4327c0ad-43c3-4871-ba9b-d339742ef280">
    <img width="1166" alt="updated bucket" src="https://github.com/user-attachments/assets/f7d40bdb-57b1-462b-a4d5-c670a52fbb9e">
  - We were also able to delete content through this same private instance.
    <img width="513" alt="successful deletion" src="https://github.com/user-attachments/assets/e215822d-86cc-4ef7-ba0f-f1d3f27635bd">
- Uploading & deleting content through a public server
  - To check the security of our policies, we attempted to upload and delete files from our s3 bucket using CLI from various public servers. 
  - As shown below, the actions were denied each time they were attempted.
<img width="568" alt="Failed upload" src="https://github.com/user-attachments/assets/4edc1022-ebbf-42f7-8064-ea78f8078a2a">
<img width="568" alt="Failed delete" src="https://github.com/user-attachments/assets/247dd080-ec0d-456c-923d-487d6f62a234">
<img width="566" alt="permission denied to public bastion host on server" src="https://github.com/user-attachments/assets/9bce9262-b386-42a9-b7ae-262801e30d61">
- However, we were able to successfully download content onto our own computers, showing that the read permissions are working.
<img width="571" alt="successful dowload" src="https://github.com/user-attachments/assets/705536cd-6dfd-44a4-8b68-62108cd5cca9">

## Limitations
- One major setback we faced during this project was when we realized that our free AWS accounts do not allow us to create and utilize IAM roles. Looking forward, we would like to expand our work by utilizing IAM roles. This would enable us to create policies that allow/restrict uploading and deleting abilities under certain conditions and then assign these policies to different IAM roles we create. This would allow us to assign roles with different permissions to different AWS resources which would help maintain separate duties and permissions within our company.
- Additionally, we realized that our static-hosted s3 website only serves static content, we could not directly implement a PHP script that would allow us to update the file links automatically when new content was uploaded. 