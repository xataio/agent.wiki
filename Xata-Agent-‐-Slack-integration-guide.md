This guide walks you through setting up a Slack app integration for the Xata Agent, allowing it to send notifications to a selected Slack channel. It is based on [Slack’s webhook guide](https://api.slack.com/messaging/webhooks).

### Step 1: Create a New Slack App

1. Open the [Slack Apps](https://api.slack.com/apps) page and click **Create New App**.

<img width="1013" alt="Screenshot 2025-03-12 at 23 56 43" src="https://github.com/user-attachments/assets/69e40402-6238-460e-966e-d8544852b4f0" />

2. Choose **From scratch**.
3. Enter `xata` as the **App Name**.
4. Select the Slack workspace where you want to install the integration, then click **Create App**.

<img width="547" alt="Screenshot 2025-03-13 at 00 00 44" src="https://github.com/user-attachments/assets/fc7f5559-39a7-45f6-83c3-c739ef65979d" />

### Step 2: Enable Incoming Webhooks

1. Navigate to the **Incoming Webhooks** page (under **Features**).
2. Toggle **Activate Incoming Webhooks** to enable them.

### Step 3: Add a Webhook to Your Workspace

1. Click **Add New Webhook to Workspace**.

<img width="721" alt="Screenshot 2025-03-13 at 00 02 22" src="https://github.com/user-attachments/assets/e0c88497-9137-4d68-b7c4-a467c310b87b" />

2. Select the Slack channel where the Xata Agent should post notifications.

<img width="600" alt="Screenshot 2025-03-13 at 00 03 58" src="https://github.com/user-attachments/assets/14ca107f-a7ed-4d40-bf4b-d73c557c2f18" />

3. Click **Allow** to generate a webhook URL.
4. Copy the webhook URL and paste it into the Xata Agent configuration.

<img width="1207" alt="Screenshot 2025-03-13 at 00 05 16" src="https://github.com/user-attachments/assets/ecb434a5-c30e-4841-bd94-7183ccdafc88" />

### Step 4: (Optional) Customize the App’s Appearance

1. Go to the **Basic Information** page.
2. Scroll down to **Display Information**.
3. Upload this [logo](https://github.com/user-attachments/assets/546d5265-a46d-4ad6-8046-a9dd6a353be7) to give the agent a face:

![xata-agent](https://github.com/user-attachments/assets/546d5265-a46d-4ad6-8046-a9dd6a353be7)

