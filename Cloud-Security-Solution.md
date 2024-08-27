# Solution Overview
# The problem:
For our project, we will be looking to address the insecurity of our company's current S3 bucket. At present, public users can read, download, insert, and delete content from our company's S3 bucket from their own computers. This presents a major risk to the security of our company's resources and data.
# The solution:
To fix this issue, we'll restrict bucket access so that only authorized users can deposit and delete content from the bucket. We want to preserve public read permissions so that public website users can still download content from the bucket onto their local computers. To do this, we will be implementing various bucket policies and VPC endpoint policies that restrict these abilities to company-specific users. We also plan on implementing CloudTrails so that we can monitor the activity in our S3 bucket and track the source of each bucket request.

# Solution Implementation
## Bucket Settings
<img width="728" alt="Screenshot 2024-08-24 at 5 38 41 PM" src="https://github.com/user-attachments/assets/f80ae64d-e228-40d9-88c8-9922cd53e667">

## Bucket Policies
### Enabling public reading

<img width="306" alt="Screenshot 2024-08-24 at 5 39 45 PM" src="https://github.com/user-attachments/assets/a99d1028-9fd4-402f-a0fc-2b56c2254ffa">

### Enabling object creation done through our private VPC endpoint

<img width="320" alt="Screenshot 2024-08-24 at 5 41 04 PM" src="https://github.com/user-attachments/assets/99730744-d4eb-48a3-8cc3-4783fc3f13a8">

### Denying object creation from external sources

<img width="315" alt="Screenshot 2024-08-24 at 5 42 01 PM" src="https://github.com/user-attachments/assets/a335849b-248d-40c6-bf38-7f677eceae9e">

### VPC Endpoint Policies
### PHP Script

## Results