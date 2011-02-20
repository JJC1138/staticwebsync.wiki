# staticwebsync

staticwebsync is a command-line tool for automating the fiddly aspects of hosting your static web site on Amazon S3 or CloudFront.

### Why would I want to host my web site on S3/CloudFront?

Obviously a static web site can be hosted with squillions of different hosting companies using shared or dedicated servers, but S3 and CloudFront have some distinct advantages:

* **Scalability** S3 and CloudFront can support web sites of any size and popularity so if you're site gets featured on the front pages of Digg and Slashdot, Daring Fireball and Stephen Fry's Twitter on the same day then it would still be available.
* **Speed** CloudFront is a CDN (Content Delivery Network) that caches the contents of your site in numerous servers located all around the world, and users' incoming requests are automagically routed to a server near them so it's very, very, fast.
* **Pay-for-what-you-use pricing with no minimums** Web hosting companies often offer cheap-looking hosting deals with "unlimited" bandwidth and storage, but where "unlimited" is actually defined in the small print as something like "as much as you can use on one server with a small hard drive and network connection, without disrupting any of the other 5000 users that we've crammed on there with you." With S3/CloudFront you [pay by the gigabyte](http://aws.amazon.com/s3/#pricing) for only the storage and bandwidth that you actually use (and a small per-request fee).
* **Reliability** Amazon S3 has a [99.9% uptime service level agreement](http://aws.amazon.com/s3-sla/).

### Why wouldn't I want to host my web site on S3/CloudFront?

### Why would I want to use staticwebsync to set it up?
Configuring S3 and CloudFront for web site hosting requires a number of steps that have to be done manually when using other tools, and synchronizing your files also requires effort to get right. The goal of staticwebsync is that you should be use it without having to know anything about the details of how S3 and CloudFront work. You simply use a command like:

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
