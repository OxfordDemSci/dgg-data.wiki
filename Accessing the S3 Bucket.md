
# AWS console
If you have an AWS account with S3 Reader permissions you can browse the bucket via the web console here:
https://s3.console.aws.amazon.com/s3/buckets/www.digitalgendergaps.org?prefix=data/&region=eu-west-3

# AWS CLI
Using the AWS CLI you can sync folders or the entire bucket using the following command
```bash
aws s3 sync s3://www.digitalgendergaps.org
```

# AWS boto python library
See [S3_bucket.py]() for an example of using the boto library to access s3.
For basic IO operations we first create a client instance using credentials stored in a file. The credentials required are an AWS CLI access key with S3 reader permissions.
```python
import boto3, json
with open(key_filepath) as key_file:
	s3_keys = json.load(key_file)
	client = boto3.client('s3', **s3_keys)
```
The client can then be used to access files in the bucket.
```python
file_key = 'data/models2.json'
client.get_object(Bucket='www.digitalgendergaps.org', Key=file_key)
```
# URL
The collections can be accessed via the public URLs using a browser or CLI. This approach requires knowledge of the [storage scheme](S3 Storage Scheme.md), or using one of the stored index files.
Links take the form:
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/models2.json
This is the model index for daily results using the second model version.
See [index.py]() for an example of using the index files and accessing data via URL.
