1. Downloading version 2

https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

2. I used Mac so I used this link for a reference: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-mac.html

once done with downloading it then check if AWS CLI is installed:

$ which aws

$ aws --version

3. add credentials

$ aws configure --profile **USERNAME**
AWS Access Key ID [None]: ...CNYUY2X
AWS Secret Access Key [None]: .....WXewfnqa2b

Default region name [None]: us-east-1

Default output format [None]: json

Check if it is added at:
~/.aws/config
4. 