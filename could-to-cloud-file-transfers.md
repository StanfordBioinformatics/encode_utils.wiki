# Index
1. [S3 to S3](#s3-to-s3)
2. [GCP to S3](#gcp-to-s3)

## S3 to S3
The source bucket needs to have a bucket policy that grants the destination AWS account GET privileges on source objects. The bucket policy will need to know the 12-digit AWS account ID of the destination account, which for the ENCODE DCC is 618537831167.

The bucket policy to add to the source bucket looks like this:

```
#Bucket policy set up in the source AWS account.
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DelegateS3Access",
            "Effect": "Allow",
            "Principal": {"AWS": "618537831167"},
            "Action": ["s3:ListBucket", "s3:GetObject"],
            "Resource": [
                "arn:aws:s3:::sourcebucket/*",
                "arn:aws:s3:::sourcebucket"
            ]
        }
    ]
}
```
Replace the example bucket name (sourcebucket) with your bucket's name. You don't really need to include the "s3:ListBucket" action, but I've included here to make it easy for testing to ensure that a user from the destination bucket can access your bucket with a command such as ``aws s3 ls s3://sourcebucket``.  Once you have this confirmation, you can remove that action if you don't need it. 

Before a user of the of the destination account can access your bucket, however, a root user of the account you authorized (618537831167) must delegate its new powers to one or more IAM users.  IAM user privileges must be explicitly delegated from the root account. To delegate this authority to individual an IAM user, a root account can attach a user policy to the IAM user.  However, if multiple IAM users should be delegated the same authority, then it's best to make sure that they the IAM users are all in the same group, to which a single group policy can be attached.   

 
See this [[AWS documentation|https://aws.amazon.com/premiumsupport/knowledge-center/account-transfer-s3/]] for more details. 

## GCP to S3

You must have gsutil installed and configured with your credentials. That's it!

### Tips on configuring gsutil
I recommend installing gsutil as part of the Google Cloud SDK. You can instead install it as a stand-alone tool, but the way you set up credentials is different and I find it easier with the former. If you have the stand-alone tool, set up your credentials with ``gsutil config``. If instead you installed it via the Google Cloud SDK, use ``gsutil auth login``, which will start and OAuth2 flow.  See [[here|https://cloud.google.com/storage/docs/interoperability]] for more details on what has just been discussed. To see the where your configuration file is stored, run the command ``gsutil version -l``.  


Note: according to the [[GCP documentation|https://cloud.google.com/storage/docs/gsutil/commands/config]], the ``.boto`` configuration file for gsutil can be updated with the AWS credentials in order to be able to use gsutil to copy from GCP to S3.  But a better (seemingly undocumented) way I have found is that setting the AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY environment variables also works (imitating how things are done with the AWS CLC. You can even use your standard AWS config file instead at ``~/.aws/credentials`` and that'll work as well. Since encode_utils already sets the AWS environment variables, you don't have to worry about the AWS side of things. 