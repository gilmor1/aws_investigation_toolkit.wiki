Welcome to the aws_investigation_toolkit wiki!

![](https://drive.google.com/uc?export=&confirm=no_antivirus&id=0B5Hh_8CChN68ak9pMTVuWG5TbTQ)


So why S3?
This project currently aims to address CloudTrail needs. CloudTrail goes to S3, its what it does. So why send it to a log aggregation platform, further duplicating the data? Why not store it once (or twice for redundancy if you don't trust S3).

So why Athena?
Because its one of the only services you won't need to ingest or stage the data somewhere else. Its only new so its a little feature poor, but its growing up. 