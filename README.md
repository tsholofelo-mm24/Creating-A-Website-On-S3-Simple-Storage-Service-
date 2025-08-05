# Creating A Website On S3 (Simple-Storage-Service)

<img width="624" height="307" alt="image" src="https://github.com/user-attachments/assets/13169f33-77bd-4f4e-b97a-c06063e30ae8" />



The Steps are as follows:

# STEP 1: CONNECT TO AN AMAZON LINUX EC2 INSTANCE USING SSM 

<img width="624" height="140" alt="image" src="https://github.com/user-attachments/assets/83f96f9b-954c-450d-b73a-ec9d90a6b158" />


# STEP 2: CONFIGURE THE AWS CLI

After logging in type: **aws configure**



<img width="624" height="139" alt="image" src="https://github.com/user-attachments/assets/0a8218ac-9a11-4f94-9581-98ea483e805e" />




<img width="624" height="194" alt="image" src="https://github.com/user-attachments/assets/c1367da3-df2c-4c99-8d00-1b0b28c2f557" />





# STEP 3: CREATE AN S3 BUCKET USING THE AWS CLI

* Create an S3 bucket with your Intials and Surname like the one below.
  
3.1 Type the following >
       **aws s3api create-bucket --bucket teehopey249 --region us-west-2 createbucket consntraint=us-west-2**

<img width="624" height="74" alt="image" src="https://github.com/user-attachments/assets/70252880-b2db-4cbf-be84-67c3df3f470a" />




# STEP 4: CREATE A NEW IAM USER THAT HAS FULL ACCESS TO AMAZON S3

* 4.1  Type the following **aws iam create-user --user-name awss3user**

* After doing so create a username and password.

Followed by > **aws iam create-login-profile --user-name awss3user --password Training123!**

<img width="624" height="232" alt="image" src="https://github.com/user-attachments/assets/db3ab27f-6508-4423-ba9f-e14de419c227" />

















   <img width="624" height="343" alt="image" src="https://github.com/user-attachments/assets/89c488a3-f050-48ac-8092-e42d8eb2b51e" />










   <img width="624" height="280" alt="image" src="https://github.com/user-attachments/assets/38e1f9c0-b6c2-48dc-87e1-f9473ffaaebb" />






* 4.2 - ADJUST S3 BUCKET PERMISSIONS


    <img width="624" height="247" alt="image" src="https://github.com/user-attachments/assets/9c9d4c7c-9b82-4858-a27a-a43ccf2a0ed5" />





  
* 4.2 - EXTRACT THE FILES THAT YOU NEED FOR THIS LAB

  
* Type the following on the image below to initiate the process.


     <img width="329" height="81" alt="image" src="https://github.com/user-attachments/assets/854da9f8-4d39-4c94-9951-9d1b806eac4a" />



  
* 4.3 - UPLOAD FILES TO AMAZON S3 BY USING THE AWS CLI
  
    <img width="624" height="85" alt="image" src="https://github.com/user-attachments/assets/c1d17b48-78dc-4921-9814-06ebf1629d06" />








    <img width="624" height="108" alt="image" src="https://github.com/user-attachments/assets/7dded7e4-75a8-411c-ab9b-fb09378ceae2" />







    
    <img width="624" height="69" alt="image" src="https://github.com/user-attachments/assets/922757b5-69f9-40ce-94c9-cad355b304c2" />






_All the steps are completed. These are all the steps you need to create a Website on Amazon S3._





