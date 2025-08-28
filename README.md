# AWS Static Website Hosting Mini Project

## Project Overview
This project demonstrates hosting a static website on **AWS S3**. The website is built using **HTML** and **CSS** and showcases basic web development skills along with cloud deployment knowledge.

## Features
- Fully static website using HTML & CSS
- Hosted on **AWS S3**
- Public access enabled via S3 bucket policy

## Tools & Technologies
- HTML, CSS
- AWS S3
- Git & GitHub

## Steps to Host on AWS S3

1. **Login to AWS Management Console**.
2. **Create an S3 bucket** with a unique name.
3. **Enable Static Website Hosting** in bucket properties.
4. **Upload all website files** (index.html, style.css).
5. **Set bucket policy** for public access:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cv-harithas/*"
    }
  ]
}# resume-aws-s3
# resume-aws-s3
# resume-aws-s3
