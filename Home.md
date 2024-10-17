Welcome to the Project-1-Part3 wiki!
### Deploying a Static Website on S3

In this project, we successfully deployed a static website on AWS S3. Below, we'll walk through the steps we followed along with screenshots as proof of the S3 setup.

#### 1. **Setting Up the S3 Bucket**
First, we created an S3 bucket. During the setup, we made sure to enable the "static website hosting" option and set the correct permissions for public access.

https://github.com/siddheshmore12/Project-1-Part3/blob/fefc5d1d76f916e97751c49738a3af44156e0826/S3/IMG-20241007-WA0012.jpg

#### 2. **Uploading the Website Files**
Once the bucket was ready, we uploaded all the necessary files for the website. This included the HTML, CSS, and any other static assets like images. The "Upload" section in S3 made it easy to drag and drop our files directly into the bucket.

https://github.com/siddheshmore12/Project-1-Part3/blob/b8421c3c71ec0ffb57394fb70c09803cab364483/S3/IMG-20241007-WA0015.jpg


#### 3. **Setting Bucket Permissions**
To allow public access to the website, we configured the bucket’s permissions. We edited the bucket policy to ensure that anyone can view our website’s files.

(https://github.com/siddheshmore12/Project-1-Part3/blob/b8421c3c71ec0ffb57394fb70c09803cab364483/S3/IMG-20241007-WA0014.jpg)

#### 4. **Enabling Static Website Hosting**
Under the properties tab of the S3 bucket, we enabled static website hosting. We provided the name of our index document (index.html) and error document to make sure the website runs smoothly.



#### 5. **Accessing the Website**
After the configuration was completed, we accessed the website using the bucket's assigned URL, which was automatically generated after enabling the static website hosting option.

Here’s the URL for our live website:
(https://aws-websystem-project1.s3.us-west-1.amazonaws.com/Group9_Project-main/index.html)

https://github.com/siddheshmore12/Project-1-Part3/blob/b8421c3c71ec0ffb57394fb70c09803cab364483/S3/IMG-20241007-WA0013.jpg


---

By the end of this process, we had our static website live on AWS S3, and it was accessible via the provided URL. The setup was smooth, and now we have a solid understanding of how S3 can be used to host static websites.

Link to the YouTube Video:
https://youtu.be/q1uqr_k5izE

Link to the URl:
https://aws-websystem-project1.s3.us-west-1.amazonaws.com/Group9_Project-main1/index.html