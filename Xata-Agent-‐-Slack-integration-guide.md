This guide walks you through setting up a Slack app integration for the Xata Agent, allowing it to send notifications to a selected Slack channel. It is based on [Slack’s webhook guide](https://api.slack.com/messaging/webhooks).

### Step 1: Create a New Slack App

1. Open the [[Slack Apps](https://api.slack.com/apps)](https://api.slack.com/apps) page and click **Create New App**.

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
3. Upload a logo to personalize the integration.

---

----

This guide describes how to create a Slack app integration for the Xata agent. It is based on this [guide](https://api.slack.com/messaging/webhooks) from the Slack docs. You will be able to choose a channel where the agent posts notifications.

* Go to the [Slack apps](https://api.slack.com/apps) page and click **Create New App**.

<img width="1013" alt="Screenshot 2025-03-12 at 23 56 43" src="https://github.com/user-attachments/assets/69e40402-6238-460e-966e-d8544852b4f0" />

* Choose **From scratch**

* For the app name, enter `xata`. Select the workspace where you want to install the integration, then click **Create App**.

<img width="547" alt="Screenshot 2025-03-13 at 00 00 44" src="https://github.com/user-attachments/assets/fc7f5559-39a7-45f6-83c3-c739ef65979d" />


* Go to the **Incoming Webhooks** page (under **Features**) and enable incoming webhooks.

* Click **Add New Webhook to Workspace**:

<img width="721" alt="Screenshot 2025-03-13 at 00 02 22" src="https://github.com/user-attachments/assets/e0c88497-9137-4d68-b7c4-a467c310b87b" />

* Select the channel where you'd like to send notifications:

<img width="600" alt="Screenshot 2025-03-13 at 00 03 58" src="https://github.com/user-attachments/assets/14ca107f-a7ed-4d40-bf4b-d73c557c2f18" />

* Copy the Webhook URL and paste it in the Xata Agent input box:

<img width="1207" alt="Screenshot 2025-03-13 at 00 05 16" src="https://github.com/user-attachments/assets/ecb434a5-c30e-4841-bd94-7183ccdafc88" />

* [Nice to have] Add the logo: Go to the **Basic Information** page, scroll down to **Display Information** and upload the logo.