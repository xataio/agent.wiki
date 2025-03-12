This guide describes how to create a Slack app integration for the Xata agent. It is based on this [guide](https://api.slack.com/messaging/webhooks) from the Slack docs. You will be able to choose a channel in which the Agent posts notifications.

* Go to the [Slack apps](https://api.slack.com/apps) page and click **Create New App**.

<img width="1013" alt="Screenshot 2025-03-12 at 23 56 43" src="https://github.com/user-attachments/assets/69e40402-6238-460e-966e-d8544852b4f0" />

* Choose **From scratch**

* For the app name, choose `xata`. Choose the workspace in which you'd like to install the integration. Click **Create App**.

<img width="547" alt="Screenshot 2025-03-13 at 00 00 44" src="https://github.com/user-attachments/assets/fc7f5559-39a7-45f6-83c3-c739ef65979d" />


* Go to the **Incoming Webhooks** page (under **Features**). Enable incoming webhooks.

* Click **Add New Webhook to Workspace**:

<img width="721" alt="Screenshot 2025-03-13 at 00 02 22" src="https://github.com/user-attachments/assets/e0c88497-9137-4d68-b7c4-a467c310b87b" />

* Choose the channel where you'd like to send notifications to:

<img width="600" alt="Screenshot 2025-03-13 at 00 03 58" src="https://github.com/user-attachments/assets/14ca107f-a7ed-4d40-bf4b-d73c557c2f18" />

* Copy the Webhook URL and paste it in the Xata Agent input box:

<img width="1207" alt="Screenshot 2025-03-13 at 00 05 16" src="https://github.com/user-attachments/assets/ecb434a5-c30e-4841-bd94-7183ccdafc88" />

* [Nice to have] Add the logo: Go to the **Basic Information** page, scroll down to **Display Information** and upload the logo.