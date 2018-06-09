## S3 to S3
The source bucket needs to have a bucket policy that grants the destination AWS account ID GET privileges on source objects.  The bucket policy will need to know the AWS Account ID of the destination account.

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

See this [[AWS documentation:https://aws.amazon.com/premiumsupport/knowledge-center/account-transfer-s3/]] for more details. 

## GCP to S3
https://cloud.google.com/storage/docs/interoperability