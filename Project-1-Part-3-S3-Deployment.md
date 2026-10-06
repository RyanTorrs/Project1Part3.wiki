# Welcome to Group 2's Project 1 PART 3 - Implementing via AWS S3 wiki!
 This is a short series of text and screenshots documenting the process of deploying our site to AWS S3! If you want to see the YouTube video instead you are more than welcome to! The screenshots came from us recording our process live. 
## YouTube link:
[Link](https://www.youtube.com/watch?v=vfbo0SOImT4&t=24s)
## Website link:
[Pinboard Studio](http://pinboardstudio.s3-website-us-east-1.amazonaws.com)
## The beginning. AWS S3 Bucket. 
<img width="1880" height="901" alt="Screenshot 2026-10-05 101922" src="https://github.com/user-attachments/assets/8a8e5ae2-db56-469b-a24f-913a63e9b999" />
 We first need to go to the AWS S3 page after logging into AWS, and we created the S3 bucket. 
<img width="1868" height="701" alt="Screenshot 2026-10-05 102302" src="https://github.com/user-attachments/assets/79e0947b-0f4a-4bd3-b687-e7a52ee329cb" />
 We need set this up with the very basic configurations for every option, most of which were already filled since they were the basic settings. We set the bucket name to "pinboardstudio" our website's brand name. We then enabled public access for this bucket so you can access it as well. 
<img width="1876" height="648" alt="Screenshot 2026-10-05 102229" src="https://github.com/user-attachments/assets/d2183c8b-755e-4228-998a-078e0472997b" />
 We also set it to have the default encryption. Then we simply created the bucket!
<img width="1879" height="707" alt="Screenshot 2026-10-05 102247" src="https://github.com/user-attachments/assets/f02b5a7b-c2f9-4c10-a9b6-5b8538a9a6a2" />
<img width="1889" height="674" alt="Screenshot 2026-10-05 102313" src="https://github.com/user-attachments/assets/7a60c62b-1dc1-4b63-92da-6af02fb599de" />

## Setting up the properties
We first had to enable Static website hosting, and then specify that we are using index.html. 
<img width="1718" height="259" alt="Screenshot 2026-10-05 102341" src="https://github.com/user-attachments/assets/b66ea7b7-8fd1-4caf-951b-1ebe34d274d7" />
<img width="1621" height="728" alt="Screenshot 2026-10-05 102524" src="https://github.com/user-attachments/assets/a98e1238-d485-4684-8235-cb59983d76c6" />
<img width="1660" height="394" alt="Screenshot 2026-10-05 102550" src="https://github.com/user-attachments/assets/984c2b58-ad94-4f44-8b49-93d6ae635951" />
From there we now had a website link! It didn't work at this stage. Which was to be expected! We had no files uploaded yet so there was nothing to show!
<img width="1068" height="335" alt="Screenshot 2026-10-05 102557" src="https://github.com/user-attachments/assets/468bc334-27d9-4018-b789-83692eeeb42e" />
Also nothing had any permission to run on this website, so we had to go over to the permissions tab and add a rule allowing access to the objects on the website for users. This allows the code to be accessed and interacted with, thus letting the website link to actually load later on in the process, and allowing the use of the different parts of our website. 
<img width="246" height="97" alt="Screenshot 2026-10-05 102610" src="https://github.com/user-attachments/assets/c41a46d2-99d0-4a12-b3c9-fd3195ce567f" />
<img width="1672" height="772" alt="Screenshot 2026-10-05 103227" src="https://github.com/user-attachments/assets/05d88874-17e0-4965-82af-b9f2fbe715f7" />
## Creating and Uploading the files
From there we just needed to upload the files! Santos and Ryan made a couple of mistakes, which were recorded and uploaded to YouTube (we have a proper disclaimer in the video telling the viewer the exact timestamp to skip to for the actual solution and deployment. We felt it necessary to show the entire process, including the mistakes. However we are not including them here). We went into WebStorm and created a production ready index.html file and assets using "npm run build" and uploaded those files onto the S3 objects tab. 
<img width="742" height="323" alt="Screenshot 2026-10-05 105334" src="https://github.com/user-attachments/assets/8ebd9d8d-aaa8-4405-9215-758c91c496b1" />
<img width="1652" height="752" alt="Screenshot 2026-10-05 103244" src="https://github.com/user-attachments/assets/d0010784-ff8c-4fa1-9b55-4f647ff8027e" />
<img width="2467" height="1015" alt="Screenshot 2026-10-05 210738" src="https://github.com/user-attachments/assets/3e6e0986-001c-49a2-a8aa-2bd7e337d282" />
<img width="2316" height="887" alt="Screenshot 2026-10-05 210749" src="https://github.com/user-attachments/assets/5c8f522c-cf85-404e-a032-4aaa5082a8fd" />
## Screenshot of the Website running. 
<img width="2388" height="1265" alt="Screenshot 2026-10-05 210907" src="https://github.com/user-attachments/assets/46d96754-3186-4d86-a2bb-bfa025cb43ae" />
Here is the running website! Everything works as intended! We were very excited for this part. 
## Amazon Billing and Cost Management Pricing Calculator
For the final part of part 3 we went ahead and tried to figure out how much money it would cost to run this website continuously from the AWS S3 bucket. We set the expected usage estimates as low as we could and decided on at least 66 requests, with roughly 1 GB used per month. This would cost us roughly $0.03 per month with continuous non-stop hours of hosting.
<img width="2178" height="1134" alt="Screenshot 2026-10-05 084625" src="https://github.com/user-attachments/assets/12d5caf6-324a-4b17-8166-68675357068e" />
<img width="195" height="113" alt="Screenshot 2026-10-05 105300" src="https://github.com/user-attachments/assets/9704a564-bee9-43b4-a531-d7ea1c52e850" />
<img width="2067" height="758" alt="Screenshot 2026-10-05 211524" src="https://github.com/user-attachments/assets/8442551a-7695-41fc-bcde-1e02100cba89" />
