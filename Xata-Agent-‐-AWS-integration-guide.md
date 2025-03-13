This guide walks you through creating an IAM policy and user to be used by the Xata Agent.

### Step 1: Create an IAM Policy
1. Open the **IAM Console**, navigate to the **Policies** page, and click **Create policy**.
2. Switch to the **JSON editor** and enter the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "rds:DescribeDBInstances",
                "rds:DescribeDBClusters",
                "rds:ListTagsForResource",
                "rds:DescribeDBClusterSnapshots",
                "rds:DescribeDBInstanceAutomatedBackups",
                "rds:DescribeDBSnapshots",
                "rds:DescribeDBLogFiles"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:ListMetrics",
                "cloudwatch:GetMetricData"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams",
                "logs:GetLogEvents",
                "logs:FilterLogEvents"
            ],
            "Resource": "*"
        }
    ]
}
```

3. Click **Next**.
4. Enter a policy name: `XataAgentRDSPolicy`.
5. Click **Create policy**.

<img width="1212" alt="Screenshot 2025-03-12 at 23 36 12" src="https://github.com/user-attachments/assets/34dda18c-b3a5-4617-b310-2888e67d4aad" />

### Step 2: Create an IAM User
1. Navigate to the **Users** page and click **Create user**.
2. Enter `xata-agent` as the **User name**.

<img width="1520" alt="Screenshot 2025-03-12 at 23 31 48" src="https://github.com/user-attachments/assets/70ef473e-867d-4f6e-9c03-8a709a78e87d" />

3. Click **Next**.
4. Under **Permissions**, select **Attach policies directly**.
5. Search for the newly created `XataAgentRDSPolicy` and select it.

<img width="1247" alt="Screenshot 2025-03-12 at 23 43 33" src="https://github.com/user-attachments/assets/91e4c76c-c2c7-4d81-a6d4-cd5ade4fc98e" />

6. Click **Next** and then **Create User**.

### Step 3: Generate Access Keys
1. Open the **xata-agent** user settings.
2. Go to the **Security credentials** tab.
3. Under **Access keys**, click **Create access key**.
4. On the next page, select **Other**.
5. Click **Next** twice to generate the access key.
6. Download the CSV file or copy the **Access key** and **Secret access key** for use in the Agent configuration.

<img width="1123" alt="Screenshot 2025-03-12 at 23 49 12" src="https://github.com/user-attachments/assets/86656b80-bc09-422e-b856-f3572d7980c8" />
