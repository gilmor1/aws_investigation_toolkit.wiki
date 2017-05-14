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
1. Permissions
    1. Athena permissions (see install/permissions_athena.txt)
    2. CloudTrail permissions (see install/permissions_cloudtrail.txt)
    3. S3 permissions (see install/permissions_s3.txt)
2. Activate Cloudtrail (or user CloudFormation, automation yay!)
    1. Trail Name: "investigation_toolkit"
    2. Apply trail to all regions: Yes
    3. Management Events, Read/Write events: All
    4. Data events: N/A, we don't support these (yet....)
    5. Storage Location, Create a new S3 bucket: Yes
    6. Storage Location, S3 bucket: "investigation_toolkit"
    7. Storage Location, Advanced, Enable log file validation: No
3. Setting up Athena
    1. Database: Create new database
    2. Database name: "investigation_toolkit_database"
    3. Add table: "investigation_toolkit_table"
    4. <not finished>







