What happens when an instance stops running?

Answer and Solution: When an instance stops, there is a loss of data where we have to create instances again. To prevent re-setup, We can create the image and can be viewed under AMI. Next We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. You can launch the AMI as an EC2 instance.Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions, and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS.Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user. Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then Upload the image to the S3 bucket. Now run the AWS CLI command import-image. Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.

![page 1](https://user-images.githubusercontent.com/79540472/109618278-32ea0480-7aec-11eb-88bd-64448c709140.png)

![page2](https://user-images.githubusercontent.com/79540472/109618283-33829b00-7aec-11eb-84cf-ce44e94e538d.png)

![page3](https://user-images.githubusercontent.com/79540472/109618285-341b3180-7aec-11eb-9345-11f35384396a.png)

![page4](https://user-images.githubusercontent.com/79540472/109618288-34b3c800-7aec-11eb-9038-99f4c8587788.png)

![page5](https://user-images.githubusercontent.com/79540472/109618290-354c5e80-7aec-11eb-91d9-5e3d63b233cc.png)


