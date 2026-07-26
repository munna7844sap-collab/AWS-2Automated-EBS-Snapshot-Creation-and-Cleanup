# AWS-2Automated-EBS-Snapshot-Creation-and-Cleanup
2.Automated EBS Snapshot Creation and Cleanup using AWS Lambda
Project Architecture
                Amazon EventBridge
                    (Weekly)
                        │
                        ▼
                 AWS Lambda (Python)
                        │
        ┌───────────────┼────────────────┐
        │                               │
        ▼                               ▼
Create EBS Snapshot             Delete Old Snapshots
        │                               │
        ▼                               ▼
     Add Tag                  Older than 30 Days

Prerequisites:
AWS Account
IAM Permission to create Lambda
Existing EC2 Instance
Existing EBS Volume
Python 3.14 Runtime
Region: us-east-1

Step 1: Create or Identify an EBS Volume

<img width="1111" height="490" alt="image" src="https://github.com/user-attachments/assets/88f86257-8a4f-4a73-ae63-e683d88aacb7" />

Step 2: Create IAM Role for Lambda
<img width="1349" height="536" alt="image" src="https://github.com/user-attachments/assets/3756cab9-789d-4e1c-b913-0f775a1665da" />

<img width="1063" height="506" alt="image" src="https://github.com/user-attachments/assets/320a8308-0692-47b0-b576-25ba4ab78604" />

Step 3: Attach Inline Policy

Open the role
Permissions
→ Add Inline Policy
→ JSON

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SnapshotPermissions",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot",
        "ec2:DescribeSnapshots",
        "ec2:DeleteSnapshot",
        "ec2:CreateTags",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}

<img width="1322" height="532" alt="image" src="https://github.com/user-attachments/assets/0a9be6ba-2696-40c3-9803-3331c116a414" />

<img width="1338" height="532" alt="image" src="https://github.com/user-attachments/assets/a8c3c1b4-c6f4-4a83-bcd8-c4911d0206ae" />

Step 4: Create Lambda Function
Go to

Lambda
→ Create Function

Choose: Author from scratch

Function Name: EBS-Snapshot-Backup
Runtime: Python 3.13

Execution Role: Use Existing Role
Lambda-EBS-Snapshot-Role

Click: Create Function
<img width="1059" height="589" alt="image" src="https://github.com/user-attachments/assets/73b60b74-09b7-4065-9865-7c9c932b5641" />
Step 5: Lambda Code

Replace

import json

with
import boto3
from datetime import datetime, timezone, timedelta

ec2 = boto3.client('ec2')

# Replace with your EBS Volume ID
VOLUME_ID = "vol-0c8b39d272f800c6c"

RETENTION_DAYS = 30


def lambda_handler(event, context):

    # -------------------------------
    # Create Snapshot
    # -------------------------------

    snapshot = ec2.create_snapshot(
        VolumeId=VOLUME_ID,
        Description="Automated Lambda Backup"
    )

    snapshot_id = snapshot['SnapshotId']

    ec2.create_tags(
        Resources=[snapshot_id],
        Tags=[
            {
                'Key': 'CreatedBy',
                'Value': 'Lambda-Backup'
            }
        ]
    )

    print(f"Snapshot Created: {snapshot_id}")

    # -------------------------------
    # Cleanup Old Snapshots
    # -------------------------------

    snapshots = ec2.describe_snapshots(
        OwnerIds=['self'],
        Filters=[
            {
                'Name': 'tag:CreatedBy',
                'Values': ['Lambda-Backup']
            }
        ]
    )

    delete_before = datetime.now(timezone.utc) - timedelta(days=RETENTION_DAYS)

    deleted = []

    for snap in snapshots['Snapshots']:

        if snap['StartTime'] < delete_before:

            ec2.delete_snapshot(
                SnapshotId=snap['SnapshotId']
            )

            deleted.append(snap['SnapshotId'])

            print(f"Deleted Snapshot: {snap['SnapshotId']}")

    return {
        "Created Snapshot": snapshot_id,
        "Deleted Snapshots": deleted
    }

    <img width="1058" height="589" alt="image" src="https://github.com/user-attachments/assets/546990a2-74c3-47af-9332-fdfb0fb18816" />

<img width="1056" height="570" alt="image" src="https://github.com/user-attachments/assets/104344e3-018e-415c-be0e-48c54180693b" />
Expected Output:

{
  "Created Snapshot": "snap-0123456789abcdef",
  "Deleted Snapshots": []
}

Step 6: Test Cleanup

Normally, cleanup occurs for snapshots older than 30 days. For testing, temporarily change:

RETENTION_DAYS = 30

to

RETENTION_DAYS = 0

Step 7: Configure EventBridge

Go to

Amazon EventBridge

↓

Rules

↓

Create Rule

Rule Name

Weekly-EBS-Backup

Rule Type

Schedule

Select

Recurring Schedule

Cron Expression

cron(0 2 ? * SUN *)

This runs:

Every Sunday
2:00 AM UTC

Target

Lambda Function

↓

EBS-Snapshot-Backup

Create Rule.

Step 8: Verify Scheduled Execution

Go to:

Lambda
→ Monitor
→ View CloudWatch Logs

Example log:

START RequestId: xxxxx

Snapshot Created:
snap-01ab23cd45ef67890

Deleted Snapshot:
snap-09876abcd54321ef

END RequestId
Expected Output

First execution:

Snapshot Created:
snap-0123456789

Deleted Snapshots:
[]

After snapshots exceed the retention period (or with RETENTION_DAYS = 0 during testing):

Snapshot Created:
snap-0abcdef12345

Deleted Snapshot:
snap-01234abcde
Deleted Snapshot:
snap-05678fgfdtgy
<img width="1324" height="652" alt="image" src="https://github.com/user-attachments/assets/9656c25c-3487-4232-9123-7161f0921455" />

https://github.com/munna7844sap-collab/AWS-2Automated-EBS-Snapshot-Creation-and-Cleanup/edit/main/README.md
