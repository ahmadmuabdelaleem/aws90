**to run aws cli :**
1) obtain access key id and secret access key from aws console
2) run aws configure in terminal
3) enter the access key id and secret access key and region and output format
4) now you can run aws cli commands
ex: aws s3 ls

**you can have multiple profiles by using --profile <profile_name>**

~/.aws/credentials

[profile dev]
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

ex: aws s3 ls --profile <profile_name>

