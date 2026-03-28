<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Three-Tier Web App

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-threetier)

**Author:** Precious Ihuoma Ihedoro  
**Email:** preciousihuomaihedoro@gmail.com

---

## Build a Three-Tier Web App

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_2b3c4d5e)

---

## Introducing Today's Project!

In this project, I will demonstrate how to build a three-tier web application using AWS serverless services.

I'm doing this project to learn how cloud applications are structured and how AWS services like S3, Lambda, API Gateway, and DynamoDB work together to create a scalable application.

### Tools and concepts

Services I used were Amazon S3 for static website hosting, CloudFront for global content delivery, API Gateway for managing API requests, Lambda for serverless backend logic, and DynamoDB for data storage. Key concepts I learnt include Lambda functions, API Gateway integration, CORS configuration, frontend-backend communication, debugging errors using browser developer tools, and managing CloudFront caching in distributed architectures.

### Project reflection

This project took me approximately 6-7 hours to complete. The most challenging part was debugging errors between the different AWS services. It was most rewarding to see the application finally work after connecting all three tiers successfully.

I chose to do this project today because I am working on building my cloud skills and portfolio projects to better prepare myself for cloud and software engineering opportunities. Something that would make learning with NextWork even better is more simplified explanations of complex concepts and more guidance for debugging common errors beginners may face.

---

## Presentation tier

For the presentation tier, I will set up an S3 bucket to host the website files and configure CloudFront to distribute the content globally because this tier is responsible for presenting the application to users and improving performance and accessibility.

 I accessed my website by copying the CloudFront distribution URL and opening it in my browser. CloudFront delivered my website globally by connecting to my S3 bucket and serving my website files.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_3a4b5c6d)

---

## Logic tier

For the logic tier, I will set up a Lambda function to process requests and retrieve data from DynamoDB, and an API Gateway to allow the website to send requests to the Lambda function. This tier handles the backend logic of the application.

The Lambda function retrieves data by taking the userId from the request and using the AWS SDK to query the DynamoDB table for matching data. It then returns the data if found or an error message if no data exists.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_6a7b8c9d)

---

## Data tier

For the data tier, I will set up a DynamoDB table because this tier is responsible for storing the application’s data. I will also add user data to the table so it can be retrieved by the Lambda function when users make requests.

The partition key for my DynamoDB table is userId, which means DynamoDB uses it as the unique identifier to organize and retrieve user data efficiently.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_u1v2w3x4)

---

## Logic and Data tier

Once all three layers are set up, the next step is to connect them by making my website send requests to the API Gateway so it can retrieve user data from Lambda and DynamoDB and display it on the page.

To test my API, I copied the invoke URL, added /users?userId=1, and opened it in my browser. The result was that the API returned the user data from DynamoDB, confirming that the API Gateway, Lambda, and DynamoDB were correctly connected.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_a112c3d5)

---

## Console Errors

The error in my distributed site was because my website was still trying to call a placeholder API URL, so it could not connect to API Gateway and retrieve data from Lambda and DynamoDB.

To resolve the error, I updated script.js by adding the correct API Gateway URL. I then reuploaded it into S3 because the website files are stored there, and updating the file allows the website to properly request data from the API.

I ran into a second error after updating script.js. This was a CORS error because my API Gateway was not yet configured to accept requests from the CloudFront domain where my frontend was hosted.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_a1b2c3d5)

---

## Resolving CORS Errors

To resolve the CORS error, I first updated my API by enabling CORS on the /users resource and allowing requests from my CloudFront website URL. This made it possible for the frontend to communicate with API Gateway.

I also updated my Lambda function because it needed to return CORS headers for the browser to allow communication between my frontend and backend. The changes I made were adding the Access-Control-Allow-Origin header to the Lambda response

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_1qthryj2)

---

## Fixed Solution

I verified the fixed connection between API Gateway and CloudFront by testing the CloudFront website again after updating the configuration, entering a valid userId, and confirming that the frontend successfully retrieved and displayed data from the backend.

![Image](http://learn.nextwork.org/sincere_turquoise_proud_alpaca/uploads/aws-compute-threetier_2b3c4d5e)

---

---
