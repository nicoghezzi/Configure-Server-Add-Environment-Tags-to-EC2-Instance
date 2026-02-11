## Overview

In this project, I automated the process of tagging EC2 instances across multiple AWS regions using Python and boto3. The goal was to standardize environment tags (such as dev or prod) so resources could be identified and managed more easily. I focused on making the script reusable and region-aware.

## Tools

I used Python with the boto3 SDK to interact with AWS EC2. I configured separate clients for different regions (us-east-1 and us-west-1) and used the AWS Console to validate the changes.

## What I Learned

I learned how to work with boto3 across multiple AWS regions and how to retrieve and iterate through EC2 instances programmatically. I also gained practical experience applying and managing tags in a consistent way to improve visibility and organization of cloud resources.

## Some Challenges

Handling multiple regions required creating separate boto3 clients and managing them correctly. I also had to navigate the EC2 response structure to extract instance IDs before applying tags.

## Takeaway

This project helped me understand how small automation scripts can improve clarity and governance in cloud environments. Tagging may seem simple, but doing it consistently and programmatically is important for cost tracking, environment separation, and operational control.