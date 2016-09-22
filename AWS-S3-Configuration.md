### Install and Configure AWS CLI
1.Create aws account if not exist

2.[Install AWS CLI](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)
**for Windows** use MSI installer
**for Linux and Mac** use pip (a package manager for Python software) or install manually with the bundled installer

3.[Configure aws commandline interface](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

### Create AWS S3 Bucket 
`$ aws s3 mb s3://your-s3bucket-name`

s3 bucket name should be unique and names can contain lowercase letters, numbers, hyphens and periods. Bucket names can only start and end with a letter or number, and cannot contain a period next to a hyphen or another period.



