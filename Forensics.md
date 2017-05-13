The forensic model is the easiest with the highest immediate return on investment (ROI), so lets start here.

How V1 is going to work:
CloudTrail > S3 Buckets > Athena Table > Prepackaged queries

Considerations:
1. Athena only seems to have the Console and JDBC, no rest API or libs for python for example :/. 
2. As a result of 1. We're going to create a good set of Prepackaged queries first. Then, as a next step finding a good, open source/free client to use the JDBC method might be better. This may allow us to save the queries in it so thats one less thing that will need to be set up.
3. Looks like the only way to create the table structure today is going to be manually in the console
4. We'll start with a table pattern for standard cloudtrail logs, then investigation the VPC Flow logs to CT, ELB logs to CT and S3 logs to CT as possible improvements

CloudTrail source documents: https://aws.amazon.com/blogs/big-data/aws-cloudtrail-and-amazon-athena-dive-deep-to-analyze-security-compliance-and-operational-activity/

Installation:
1. Activate Cloudtrail
   a. asdasd
 



