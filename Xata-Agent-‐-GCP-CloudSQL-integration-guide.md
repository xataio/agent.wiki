This guide walks you through creating a GCP IAM user to be used by the Xata Agent.

### Step 1: Create a service account

1. Open the [IAM > Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) page.
2. Click **Create service account**.
3. Name the account **xata-agent** and enter a description like `Service account for the Xata Agent.`.

<img width="595" alt="Screenshot 2025-04-06 at 09 49 31" src="https://github.com/user-attachments/assets/eb31479a-ed8f-461f-988f-1d9aef6494ee" />

4. Add the following roles: **Cloud SQL Viewer**, **Logs Viewer**, **Monitoring Viewer**.

<img width="589" alt="Screenshot 2025-04-06 at 10 01 54" src="https://github.com/user-attachments/assets/806934d9-8c2a-4250-b003-82efd970b2f9" />

5. Click Continue and then Done (skip adding granting user access).

### Step 2: Create access keys

1. Open the user you created and then switch to the **Keys** tab.
2. Click **Add key > Create new key***.
3. Leave JSON as the key type.

