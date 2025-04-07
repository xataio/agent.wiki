This guide walks you through creating a GCP IAM user to be used by the Xata Agent.

### Step 1: Create a service account

1. Open the [IAM > Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) page.
2. Click **Create service account**.
3. Name the account **xata-agent** and enter a description like `Service account for the Xata Agent.`.

<img width="595" alt="Screenshot 2025-04-06 at 09 49 31" src="https://github.com/user-attachments/assets/eb31479a-ed8f-461f-988f-1d9aef6494ee" />

4. Add the following roles: **Cloud SQL Viewer**, **Logs Viewer**, **Monitoring Viewer**.

<img width="589" alt="Screenshot 2025-04-06 at 10 01 54" src="https://github.com/user-attachments/assets/806934d9-8c2a-4250-b003-82efd970b2f9" />

5. Click Continue and then Done (skip adding granting user access).

### Step 2: Create access keys as JSON file

1. Open the user you created and then switch to the **Keys** tab.
2. Click **Add key > Create new key***.
3. Leave JSON as the key type.
4. Download the JSON file.

### Step 3: Upload the credentials JSON to the Xata Agent

1. Go to the Xata Agent **Cloud connect** integration page and upload the JSON file:

<img width="764" alt="Screenshot 2025-04-07 at 09 49 15" src="https://github.com/user-attachments/assets/d734989a-cfde-4ef3-985d-65c30559c731" />

2. After uploading, click the **Fetch Cloud SQL instances** button:

<img width="745" alt="Screenshot 2025-04-07 at 09 49 57" src="https://github.com/user-attachments/assets/e7e296b9-feb0-4368-9b15-5e12657d8478" />

3. And then associate the database with the instance:

<img width="455" alt="Screenshot 2025-04-07 at 09 51 06" src="https://github.com/user-attachments/assets/9e795e6c-3efe-4edc-bacd-4a901d65c68c" />


