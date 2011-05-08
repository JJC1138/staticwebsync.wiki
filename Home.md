# staticwebsync

staticwebsync is a command-line tool for automating the fiddly aspects of hosting your static web site on Amazon S3 or CloudFront. It automates the process of configuring the services for hosting web sites, and synchronizes the contents of a local folder to the site.

**Contents**

* [Installation](#installation)
* [Quick start](#quickstart)
* [Why would I want to host my web site on S3/CloudFront?](#whys3cf)
* [Why would I want to use staticwebsync to set it up?](#whysws)
* [Why wouldn't I want to host my web site on S3/CloudFront?](#whynots3cf)
* [How to use staticwebsync](#howto)
* [Contributing](#contributing)

### <a name="installation"></a>Installation

**Windows**: Unpack the [.zip file](https://github.com/downloads/staticwebsync/staticwebsync/staticwebsync-win32-1.0.0.zip) somewhere and put the .exe in your PATH if you want to. Strictly speaking, the "Microsoft.VC90.CRT" directory should be put in the same place as the .exe, but it's not necessary if the DLLs it contains are already installed on your system (which is likely, because they are included with many applications). The Windows version is tested on Windows 7 SP1 but should work on earlier versions too.

**Mac**: Mount the [.dmg file](https://github.com/downloads/staticwebsync/staticwebsync/staticwebsync-macos-1.0.0.dmg) and copy the staticwebsync.app inside to /Applications or wherever you like. Run the tool at a terminal from inside the .app like this: `/Applications/staticwebsync.app/Contents/MacOS/staticwebsync` You might like to put a script to run the program in your PATH with something like:

`sudo /bin/sh -c "echo /Applications/staticwebsync.app/Contents/MacOS/staticwebsync \\\"\\\$@\\\" >/usr/local/bin/sws; chmod 755 /usr/local/bin/sws"`

(I'm not very experienced with Mac OS, so advice about better packaging is very welcome.) The Mac version is tested on Mac OS X 10.6.7, but should work on 10.3 or later.

**From source (All OSes)**: staticwebsync is built using Python (tested with 2.7.1) and uses the standard distutils/setuptools setup so it can be installed using [pip](http://www.pip-installer.org/en/latest/index.html), easy_install, or setup.py. At the time of writing it requires a pre-release version of boto so I recommend installing in a [virtualenv](http://pypi.python.org/pypi/virtualenv) to avoid messing up anything else you have installed that uses boto:

```sh
virtualenv staticwebsyncenv
source staticwebsyncenv/bin/activate
pip install git+https://github.com/boto/boto.git@cd76c7e6d8c751e890e0cd44b47642c9e5d6cd8a # This is the revision of boto that was used to build the binaries so it is the most well-tested.
pip install staticwebsync
```

### <a name="quickstart"></a>Quick start

If you haven't already done so then sign up for Amazon's [S3](http://aws.amazon.com/s3/) and [CloudFront](http://aws.amazon.com/cloudfront/) services. Find your access keys in the [Security Credentials section of the Amazon Web Services site](https://aws-portal.amazon.com/gp/aws/developer/account/index.html?ie=UTF8&action=access-key#access_credentials).

To configure the services and sync your site for the first time run the tool like this:

`$ sws --access-key-id YOURACCESSKEY --secret-access-key YOURSECRETACCESSKEY www.example.com yourlocalfolder`

and then look at the end of the output for a message telling you how to set up your CNAME DNS entry for the site. Google has some good [instructions about setting up CNAMEs using various domain registrars](http://www.google.com/support/a/bin/answer.py?hl=en&answer=47283). Because of the requirement to use a CNAME, you can't use a "bare" domain like "example.com" (i.e. you have to use a prefix like "www." — see the [explanation about CNAMEs below](#cname).)

For information about other options run the tool with the `--help` argument.

### <a name="whys3cf"></a>Why would I want to host my web site on S3/CloudFront?

Hosting a site using S3 and CloudFront has some distinct advantages over traditional hosting on a shared or dedicated server:

* **Scalability** S3 and CloudFront can support web sites of any size and popularity, so they can handle even severe spikes of traffic.
* **Speed** CloudFront is a CDN (Content Delivery Network) that caches the contents of your site in numerous servers located all around the world, and users' incoming requests are automagically routed to a server near them so it's very fast.
* **Pay-for-what-you-use pricing with no minimums** Web hosting companies often offer cheap hosting deals with "unlimited" bandwidth and storage, but where "unlimited" is actually defined in the small print as something like "as much as you can use on one server with a small hard drive and network connection". S3/CloudFront [charge by the gigabyte](http://aws.amazon.com/s3/#pricing) for the storage and bandwidth that you actually use.
* **Reliability** Amazon S3 has a [99.9% uptime service level agreement](http://aws.amazon.com/s3-sla/).

### <a name="whysws"></a>Why would I want to use staticwebsync to set it up?
Configuring S3 and CloudFront for web site hosting requires a number of steps that have to be done manually when using other tools, and synchronizing new/changed files also requires effort to get right. The goal of staticwebsync is that you should be use it without having to know anything about the details of how S3 and CloudFront work. You simply use a command like:

`$ sws www.example.com yourlocalfolder`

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

### <a name="whynots3cf"></a>Why wouldn't I want to host my web site on S3/CloudFront?

* As the name suggests, staticwebsync is only for _static_ sites, that is, sites that are just a bunch of ordinary HTML files (and images and Javascript etc.), so it doesn't work with anything that needs server-side scripting, such as PHP. That means that it can't be used out-of-the-box with blogging or CMS systems like Wordpress or Drupal.
* <a name="cname"></a>The last step in configuring your staticwebsync site is to set up a CNAME DNS record to make your domain point to S3 or CloudFront. This is the only part of the configuration that staticwebsync can't do itself. Because a CNAME is required, you can't use S3 or CloudFront to host web sites at your "naked domain" address, that is, the domain without any "www." or other prefix, so if you have the domain "example.com" then you can put your web site at www.example.com, but not at example.com. You can often set up a redirect at your domain registrar/DNS service to redirect example.com to www.example.com, so it's not usually a serious problem, but some people (myself included) prefer aesthetically to see addresses in their browser without the "www.". Amazon now runs its own DNS service called Route 53, so theoretically they could add support for hosting S3/CloudFront web sites on naked domains, but they haven't announced any plans to do so yet ([let Amazon know](https://forums.aws.amazon.com/message.jspa?messageID=208614) if this is something you'd like!)
* CloudFront and S3 don't support using HTTPS (SSL) transfers with your own domain at the moment, so you shouldn't use them for web sites with private data. The way staticwebsync configures things, if you use CloudFront then you can use HTTPS for accessing your site through the ".cloudfront.net" domain, but that is misleading because the data is still transferred from S3 to CloudFront using a regular unencrypted HTTP connection so it doesn't provide full security (for anyone interested: we have to use the http-only CloudFront origin policy because the S3 website endpoints don't currently support HTTPS).

### <a name="howto"></a>How to use staticwebsync

See the Quick Start example above, and use the `--help` option for information about more options.

### <a name="contributing"></a>Contributing

Please post bug reports and feature requests in the [issues section on GitHub](https://github.com/staticwebsync/staticwebsync/issues), and patches (especially in the form of GitHub pull requests) are very welcome of course. I can be contacted at: staticwebsync at jjc1138 dot net