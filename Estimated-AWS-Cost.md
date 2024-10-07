

Component | Service | Alternative 1 (Basic) | Alternative 2 (Standard) | Alternative 3 (Advanced)
-- | -- | -- | -- | --
Application   Load Balancer | AWS ALB | 1 ALB -   $22 | 1 ALB -   $22 | 2 ALBs   - $44
Application Servers | EC2 | 2 t3.micro - $17.5 (x2) = $35 | 2 t3.medium - $73 (x2) = $146 | 2 c5.large - $119 (x2) = $238
Lambda Functions | AWS Lambda | 1M requests - $1.25 | 5M requests - $6.25 | 10M requests - $12.50
Database | Amazon   RDS | db.t3.micro   (Single-AZ) - $30 | db.t3.medium   (Single-AZ) - $66 | db.m5.large   (Multi-AZ) - $230
NoSQL Database | Amazon DynamoDB | 25 WCUs, 25 RCUs - $1.50 | 100 WCUs, 100 RCUs - $6 | 500 WCUs, 500 RCUs - $30
Storage | Amazon S3 | 50 GB - $1.15 | 100 GB - $2.30 | 500 GB - $11.50
API   Gateway | Amazon   API Gateway | 1M   requests - $3.50 | 5M   requests - $18 | 10M   requests - $35
Messaging | Amazon   SQS/SNS | 500K   requests - $0.25 | 1M   requests - $0.50 | 5M   requests - $2.50
Caching | Amazon ElastiCache (Redis) | cache.t3.micro - $15 | cache.t3.small - $30 | cache.m5.large - $118
Monitoring   and Logging | CloudWatch | Basic -   $5 | Standard   - $10 | Advanced   - $30
File Storage | EFS (Elastic File System) | 50 GB - $1.50 | 100 GB - $3.00 | 500 GB - $15
Data Transfer | Data Transfer | 50 GB outbound - $4.50 | 100 GB outbound - $9 | 500 GB outbound - $45
SSL Certificate | AWS Certificate Manager (ACM) | 1 Certificate - $0 | 1 Certificate - $0 | 1 Certificate - $0
VPC and Network Costs | VPC, NAT Gateway | 1 VPC, 1 NAT Gateway - $32 | 1 VPC, 2 NAT Gateways - $64 | 1 VPC, 2 NAT Gateways - $64



<p class=MsoNormal><b>Total Estimated Cost</b>| | Basic: <b>$151.65/month</b> |
<o:p></o:p></p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-.25in;mso-list:l0 level1 lfo1'><![if !supportLists]><span
style='mso-ascii-font-family:Aptos;mso-fareast-font-family:Aptos;mso-hansi-font-family:
Aptos;mso-bidi-font-family:Aptos'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]>Standard: <b>$383.30/month</b> | <o:p></o:p></p>

<p class=MsoListParagraphCxSpLast style='text-indent:-.25in;mso-list:l0 level1 lfo1'><![if !supportLists]><span
style='mso-ascii-font-family:Aptos;mso-fareast-font-family:Aptos;mso-hansi-font-family:
Aptos;mso-bidi-font-family:Aptos'><span style='mso-list:Ignore'>-<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]>Advanced: <b>$865.00/month</b> |<o:p></o:p></p>


