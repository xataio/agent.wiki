This guide shows you how to deploy the Xata Agent on an EC2 instance using Docker deploy:

- Create an EC2 instance using the AWS console.
- Choose a name, for example `xata-agent`.
- Select Ubuntu for the Operating System.
- Recommended instance type is `t2.medium`.
- Recommended storage is 25GB.

<img width="1330" alt="Screenshot 2025-03-13 at 00 16 52" src="https://github.com/user-attachments/assets/7b1f2657-71e1-48d3-b381-bfe629a0e44c" />

- Select or create a key pair
- Configure VPC and/or Security Group in so that the EC2 instance has access to the relevant RDS instances that you want to monitor. This depends on your networking setup.
- Click **Launch instance**.
- Connect to the newly created instance via SSH.
- Install Docker:

```sh
sudo snap install docker
```

- Clone the agent repository:

```sh
git clone git@github.com:xataio/agent.git
```

- Go to the agent repository:

```sh
cd agent
```

- Edit the `.env.production` file. Set the public URL to the DNS name or IP address of the EC2 instance (port 8080). Also, add at least the OpenAI API key.

```
# Public URL of the app
PUBLIC_URL=http://ec2-.....eu-central-1.compute.amazonaws.com:8080

# LLM API credentials
OPENAI_API_KEY=sk-proj-....
DEEPSEEK_API_KEY=
ANTHROPIC_API_KEY=
```

* Start tmux

```sh
tmux
```

* Start the agent with docker compose:

```
sudo docker compose up
```

* Open the public URL in a browser to continue the setup.