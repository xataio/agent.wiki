This guide describes how to create an IAM policy and user for the Xata Agent.

- Go to the IAM console, then to the **Policies** page, and click **Create policy**
- Switch to the JSON editor and enter the following policy:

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
                "rds:DescribeDBSnapshots"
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

- Click **Next**. On the next page, give the policy a name (e.g., `XataAgentRDSPolicy`). Then click **Create policy**.

<img width="1212" alt="Screenshot 2025-03-12 at 23 36 12" src="https://github.com/user-attachments/assets/34dda18c-b3a5-4617-b310-2888e67d4aad" />


- Go to the **Users** page and click **Create user**
- For the **User name**, enter: `xata-agent`

<img width="1520" alt="Screenshot 2025-03-12 at 23 31 48" src="https://github.com/user-attachments/assets/70ef473e-867d-4f6e-9c03-8a709a78e87d" />

- On the next page, select **Attach policies directly**, and then search for the `XataAgentRDSPolicy`:

<img width="1247" alt="Screenshot 2025-03-12 at 23 43 33" src="https://github.com/user-attachments/assets/91e4c76c-c2c7-4d81-a6d4-cd5ade4fc98e" />

- Click **Next** and then **Create User**.

- Open the settings page for the **xata-agent** user, switch to the **Security credentials** tab, look for the **Access keys** header, then click **Create access key**.
- On the next page, choose **Other**.
- Click **Next** twice to create the access key. You can download the CSV file or directly copy the **Access key** and the **Secret access key** to the Agent configuration page:

<img width="1123" alt="Screenshot 2025-03-12 at 23 49 12" src="https://github.com/user-attachments/assets/86656b80-bc09-422e-b856-f3572d7980c8" />




