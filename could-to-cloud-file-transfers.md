# Index
1. [S3 to S3](#s3-to-s3)
2. [GCP to S3](#gcp-to-s3)

## S3 to S3
The source bucket needs to have a bucket policy that grants the destination AWS account GET privileges on source objects. The bucket policy will need to know the 12-digit AWS account ID of the destination account.

The bucket policy to add to the source bucket looks like this:

```
#Bucket policy set up in the source AWS account.
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DelegateS3Access",
            "Effect": "Allow",
            "Principal": {"AWS": "222222222222"},
            "Action": ["s3:ListBucket","s3:GetObject"],
            "Resource": [
                "arn:aws:s3:::sourcebucket/*",
                "arn:aws:s3:::sourcebucket"
            ]
        }
    ]
}
```

You'll want to replace the series of twos with the account ID that the DCC specifies for their buckets. 
See this [[AWS documentation|https://aws.amazon.com/premiumsupport/knowledge-center/account-transfer-s3/]] for more details. 

## GCP to S3

You must have gsutil installed and configured with your credentials. That's it!

### Tips on configuring gsutil
I recommend installing gsutil as part of the Google Cloud SDK. You can instead install it as a stand-alone tool, but they way you set up credentials is different and I find it easier with the former. 
[[GCP documentation|https://cloud.google.com/storage/docs/interoperability]]

Note: according to the [[GCP documentation|https://cloud.google.com/storage/docs/gsutil/commands/config]], the .boto configuration file for gsutil can be updated with the AWS credentials in order to be able to use gsutil to copy from GCP to S3.  But a better (seemingly undocumented) way I have found is that setting the AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY environment variables also work (imitating how things are done with the AWS CLC. You can even use your standard AWS config file instead at ``~/.aws/credentials`` and that'll work as well. Since encode_utils already sets the AWS environment variables, you don't have to worry about the AWS side of things. 