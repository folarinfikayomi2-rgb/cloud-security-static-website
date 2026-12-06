# cloud-security-static-website

<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Fikayomi Folarin

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate how to create and host a website on an S3 bucket. I'm doing this project to learn how to create a static website using The aws S3 bucket static web hosting feature

### Tools and concepts

Services I used were S3, ACL,  static web hosting, Bucket policy Key concepts I learnt include how to configure and set up a static websiteand manage accessto it

### Time, challenges, and wins

This project took me approximately 2hrs(+Troubleshooting) The most challenging part was i uploaded the wrong file and got stuck for a while It was most rewarding to finally get tosee it all come together and gain practical knowledge on configuring a ststic website.

### ❤️ Thanks for doing this project!

I chose to do this project today because It reasonates with my cyrrent knowledge level Something that would make learning with NextWork even better is; None, Great learning experience

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will Create a bucket where i store objects files for my static website. because it is the files i store in there that'll be  eventually hosted and made public

### How long it took to create the bucket

Creating an S3 bucket took me roughly 3minutes because i had idea of it befrehand

### Region selection

The Region I picked for my S3 bucket was Europe (Stockholm) eu-north-1 because thats still the region im able to select. Im still trying tonsetup my aws advanced features.

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means a website stays unique to a user globally, Unless the user deletes the bucket

![How I Set Up an S3 Bucket](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_ba6d42ad)

## Upload Website Files to S3

### What I did in this step

In this step, I will upload files for my website because thats what will allow me to host my website on the web

### Files I uploaded

I uploaded two files to my S3 bucket - they were the index.html file and the zip which contains all other related files for the website

### How the files work together

Both files are necessary for this project as the index.html creates a structure for the website and The zip is responsible for the pictures, the styling and interactiveness of the page

![Upload Website Files to S3](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_a265af88)

## Static Website Hosting on S3

### What I did in this step

In this step, I will enable static hosting and Input the index file in the hosting because thats what will give me a public address for the soon to be publicaly accessible website

### Understanding website hosting

Website hosting means sharing files from a developers IDE and making it publicly accessible through website hosting services

### How I enabled website hosting

To enable website hosting with my S3 bucket, I Enabled the  web hosting and toggled on static website hosting. I then inputed my index file into the index input box

### Access Control Lists (ACLs)

An ACL is a rule that decides who is allowed to access a recourse or who is allowed to make changes to a resource

![Static Website Hosting on S3](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_c22c54c0)

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is the public address for the website http://nextwork-website-project-cybercert.s3-website.eu-north-1.amazonaws.com

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw Forbidden error message telling me i do not have access to the files which are just made public The reason for this error was because an bucket is made public but i still have to set a permission ACL which means files in the bucket are still private

![Bucket Endpoints](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_22ce4daf)

## Success!

### What I did in this step

In this step, I will be making the files in my bucket accessible by anyone on the internet. because the main purpose of the task is to make the website publicly accessible to everyone on the internet

### How I resolved the 403 error

To resolve this 403 Forbidden error, I Made the ACL public which also didn't resolve the issue at first but then i had to delete and reupload the files again because i made a mistake of file mismatch and had to restart the process of making it public and enabling web hosting again right from scratch

### ✅ What were the key services and concepts you learnt in this project?

Services I used were S3, ACL, Bucket policies Static web hosting, etc Key concepts I learnt include How to configure and setup a static website on the clouf

### ✅ How long did it take you to complete this project?

This project took me approximately 3 hours (+troublesooting) The most challenging part was when i uploadedthe wrong imaged folder and got stuck for a while trying to figure it out It was most rewarding to finally see the end result and now gain hands-on experience of this

### ❤️ Thanks for doing this project!

I chose to do this project today because it reasonates to my surrent level of knowlege Something that would make learning with NextWork even better is none, The tasks are great

![Success!](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_5d4474f9)

## Bucket Policies

### What I did in this extension

In this project extension I'm about to block access from external viewers from deleteing the files in my bucket I'm doing this so that my files will always stay available unless i delete them myself

### Understanding bucket policies

An alternative to ACLs are bucket policies, which are used to rule out actions that can be carried out on a resource.The benefit of using bucket policies is used to give certain actions to individuals on what the can and what they cannot do. This uses the principle of least privilege while ACLs are useful for deciding who gains access to a resourseand who is allowed to make changes to those resources

![Bucket Policies](https://nextwork.ai/fikayomi-folarin/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_sm2sm2sm)

### What my bucket policy does

My bucket policy denies any request to delete the index.html file placed in the bucket I tested this by trying to delete the index.html file i outlined in my policy and saw an error message telling me i do not have access to delete the file. I didnt have access to delete it because the principal i gave the bucket policy applies to everyone

