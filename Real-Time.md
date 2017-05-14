
CloudTrail > S3 > Event pipeline > Lambda > ((SES,SNS),(Slack))

1. Lambda reads each new file and
    1. compares to hardcoded list and the does something. (Fast ship crummy version)
    2. compares to S3 file (CSV or JSON), does something
    3. compares with method 1 or 2, webhooks out to external processor