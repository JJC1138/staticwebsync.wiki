# staticwebsync

staticwebsync is a command-line tool for automating the fiddly aspects of hosting your static web site on Amazon S3 or CloudFront.

### Why would I want to host my web site on S3/CloudFront?
* Reliability
* Scalability
* Speed

### Why would I want to use staticwebsync to set it up?
Configuring S3 and CloudFront for web site hosting requires a number of steps that have to be done manually with other tools, and synchronizing your files also requires effort to get right. The goal of staticwebsync is that you should be use it without having to know anything about the details of how S3 and CloudFront work. You simply use a command like:

`$ sws www.example.com mylocalfolder`

and that will sync the contents of mylocalfolder to S3 and CloudFront, automating all of the following:

* creating a S3 bucket for the site if one doesn't already exist
* configuring the security policy and website access properties of the bucket
* creating a CloudFront distribution if needed, and configuring it to use the S3 bucket as its origin
* uploading your local files to the bucket and setting their security policy
* setting the Internet media types (MIME types) of the uploaded files based on their filename extensions
* skipping files that already exist in the bucket and haven't changed (by comparing the MD5 hashes of the local and remote files)
* skipping local files and folders that begin with a dot, such as those used by version control systems like Git, Mercurial or Subversion
* deleting files in the bucket that no longer exist locally
* sending CloudFront cache invalidation messages for any changed files so that they are updated in the CDN servers as soon as possible
