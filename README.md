

# **AI SOC with Wazuh + DeepSeek API**


---
<img width="1056" height="717" alt="image" src="https://github.com/user-attachments/assets/73b164cd-c4c3-4760-bcf9-88c26a157637" />

---

Beginner-friendly deployment guide

Docker + Python + FastAPI



## **Project overview**

We are going to build an AI-powered Security Operations Center (AI SOC) using:

- **Wazuh:** Detects security threats and generates alerts.
- **DeepSeek API:** Analyzes security alerts using artificial intelligence.
- **Python:** Connects Wazuh to DeepSeek.
- **FastAPI:** Receives and processes security alerts.
- **Redis:** Stores incident information.
- **Docker:** Runs the application and its services.

We will not use n8n.

## **AI SOC Starter Kit**

**Project files**

Ready

The project contains 9 files:

| File                                  | Purpose                               |
| ------------------------------------- | ------------------------------------- |
| `docker-compose.yml`                  | Starts Docker services                |
| `.env.example`                        | Stores configuration examples         |
| `app/main.py`                         | Main Python application               |
| `app/Dockerfile`                      | Builds the application container      |
| `app/requirements.txt`                | Lists Python dependencies             |
| `wazuh/custom-ai-soc`                 | Connects Wazuh to the AI SOC          |
| `wazuh/ossec-integration-example.xml` | Wazuh configuration example           |
| `README.md`                           | Project documentation                 |
| `.gitignore`                          | Prevents secrets from being committed |

&#x20;Download the complete project (.zip)

# **1. Prepare your server**

First, prepare an Ubuntu server.

### **Minimum recommended resources for a lab**

| Resource         | Requirement                                  |
| ---------------- | -------------------------------------------- |
| Operating system | Ubuntu Server 24.04                          |
| CPU              | 4 cores                                      |
| RAM              | 8 GB                                         |
| Storage          | 30 GB                                        |
| Software         | Docker and Docker Compose                    |
| Network          | Access to your Wazuh server and the Internet |

You can use a virtual machine running on VMware, VirtualBox or Proxmox.

**Important:** These are starting laboratory requirements, not guaranteed production sizing.

# **2. Install Docker**

Update Ubuntu:

```
sudo apt update && sudo apt upgrade -y
```

Install Docker:

```
sudo apt install docker.io docker-compose-v2 unzip curl -y
```

Start Docker:

```
sudo systemctl enable --now docker
```

Check the installation:

```
docker --version
docker compose version
```

# **3. Download and extract the AI SOC project**

Download the ZIP file provided above and transfer it to your Ubuntu server.

Extract the project:

```
unzip ai-soc-wazuh-deepseek.zip
```

Enter the project directory:

```
cd ai-soc-wazuh-deepseek
```

Your project structure should look like this:

```
ai-soc-wazuh-deepseek/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── app/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── wazuh/
│   ├── custom-ai-soc
│   └── ossec-integration-example.xml
│
└── README.md
```

# **4. Configure the DeepSeek API**

DeepSeek will be the AI engine of your SOC.

### **Step 1: Get your API key**

Visit:

[DeepSeek Platform](https://platform.deepseek.com/?utm_source=chatgpt.com)

Create an account and generate an API key.

Keep this key private.

### **Step 2: Create your environment file**

Run:

```
cp .env.example .env
```

Open the file:

```
nano .env
```

Add your configuration:

```

DEEPSEEK_API_KEY=YOUR_DEEPSEEK_API_KEY
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-flash

WEBHOOK_TOKEN=YOUR_SECURE_WEBHOOK_TOKEN
REDIS_PASSWORD=YOUR_SECURE_REDIS_PASSWORD

ENABLE_DOCS=0
LOG_LEVEL=INFO

```

Replace the example values with your own secrets.

Generate secure random secrets using:

```
openssl rand -hex 32
```

Run this command twice: once for `WEBHOOK_TOKEN` and once for `REDIS_PASSWORD`.

# **5. Start the AI SOC using Docker**

Now we are ready to start the application.

Run:

```
docker compose up -d --build
```

This command:

1. Builds the Python application.
2. Downloads the required Docker images.
3. Starts FastAPI.
4. Starts Redis.
5. Connects the services through a Docker network.

Check the running containers:

```
docker compose ps
```

You should see:

- `ai-soc-api`
- `ai-soc-redis`

Check the application logs:

```
docker compose logs -f ai-soc-api
```

# **6. Test the AI SOC API**

Before connecting Wazuh, we need to make sure that the API is working.

Run:

```
curl http://127.0.0.1:8080/health
```

Expected response:

```
{
  "status": "ok",
  "redis": true
}
```

This means:

- FastAPI is running.
- Redis is available.
- The application is ready to receive alerts.

# **7. Connect Wazuh to the AI SOC**

Now we connect Wazuh Manager to our Python application.

### **Step 1: Copy the integration script**

On your Wazuh Manager server, copy the `custom-ai-soc` script into:

```
/var/ossec/integrations/
```

Run:

```
sudo install -o root -g wazuh -m 750 \
custom-ai-soc \
/var/ossec/integrations/custom-ai-soc
```

Make sure the script is executable and its permissions match the other Wazuh integration scripts.

### **Step 2: Configure Wazuh**

Open the configuration file:

```
sudo nano /var/ossec/etc/ossec.conf
```

Add the following integration block inside the main `<ossec_config>` element:

```

<integration>
  <name>custom-ai-soc</name>
  <hook_url>http://AI_SOC_PRIVATE_IP:8080/webhook/wazuh</hook_url>
  <api_key>YOUR_WEBHOOK_TOKEN</api_key>
  <level>10</level>
  <alert_format>json</alert_format>
</integration>

```

Replace:

- `AI_SOC_PRIVATE_IP` with your AI SOC server's private IP address.
- `YOUR_WEBHOOK_TOKEN` with the same token configured in `.env`.

The `level` value means that Wazuh will send alerts at level 10 or higher.

**Important network configuration:**

The starter project's Docker configuration listens on localhost by default.

If Wazuh and the AI SOC are on different servers, you must configure a private network connection and restrict access to the Wazuh Manager IP. Use HTTPS for communication between the servers.

### **Step 3: Restart Wazuh**

Validate your configuration using the appropriate checks for your installed Wazuh version.

Then restart:

```
sudo systemctl restart wazuh-manager
```

Check the service:

```
sudo systemctl status wazuh-manager
```

# **8. Test the complete integration**

We can now send a simulated security alert to the AI SOC.

Run this command from a machine that can access the API:

```
curl -X POST http://127.0.0.1:8080/webhook/wazuh \
-H "Content-Type: application/json" \
-H "X-AI-SOC-Token: YOUR_WEBHOOK_TOKEN" \
-d '{
  "rule": {
    "id": "5710",
    "level": 10,
    "description": "SSH failed login attempt"
  },
  "agent": {
    "id": "001",
    "name": "linux-server"
  },
  "data": {
    "srcip": "203.0.113.10",
    "dstuser": "testuser"
  },
  "full_log": "Failed password for invalid user testuser"
}'
```

This is a simulated event. The IP address belongs to a documentation-only network.

DeepSeek should analyze the event and return information such as:

- Incident type.
- Severity.
- Confidence score.
- MITRE ATT&CK techniques.
- Suspicious indicators.
- Investigation recommendations.
- Recommended response actions.

# **9. View the analyzed incidents**

The application stores incidents in Redis.

To retrieve recent incidents:

```
curl http://127.0.0.1:8080/incidents \
-H "X-AI-SOC-Token: YOUR_WEBHOOK_TOKEN"
```

To retrieve one incident:

```
curl http://127.0.0.1:8080/incidents/INCIDENT_ID \
-H "X-AI-SOC-Token: YOUR_WEBHOOK_TOKEN"
```

Replace `INCIDENT_ID` with the ID returned by the API.

# **10. How the semi-automated AI SOC works**

## **Incident response workflow**

1. **Wazuh detects a threat**

   Example: Multiple failed SSH login attempts.
2. **FastAPI receives the alert**

   The application validates the request and prepares the data.
3. **DeepSeek analyzes the alert**

   The AI identifies the possible threat and evaluates its severity.
4. **Redis stores the incident**

   The analysis is saved for further investigation.
5. **SOC analyst reviews the results**

   The analyst checks the AI recommendations and supporting evidence.
6. **Human-approved response**

   An authorized analyst can approve a remediation action through a future response module.

The current starter kit implements alert reception, AI analysis, storage and incident retrieval. It does not yet execute remediation actions.

# **11. Recommended next development phase**

Once the basic integration works, I recommend building a web-based AI SOC dashboard.

[AiStrike - Cybersecurity Excellence Awards](https://images.openai.com/static-rsc-4/19gBOHkLeZVk9wj5iW1P7gMqwYJl8vL8uSs-QYNL_zvDHKH1vvahrfSx8LRlt-AjDkUhfqdnwQG8Xo6H4XP5eGAJhTitxe535m2qQepkHanyhSWvtomOb13k8HuZLFqjQXtqoKFXoMur8NxfCs1qRFf5xqkc8sjF4y5rQ0QWh2U?purpose=inline)

[cybersecurity-excellence-awards.com](https://cybersecurity-excellence-awards.com/candidates/aistrike-2024/?utm_source=chatgpt.com)

The dashboard should include:

| Feature             | Description                                   |
| ------------------- | --------------------------------------------- |
| Security alerts     | Display incoming Wazuh alerts                 |
| AI analysis         | Display DeepSeek investigation results        |
| Threat severity     | Show critical, high, medium and low incidents |
| MITRE ATT&CK        | Display associated attack techniques          |
| Incident management | Track investigation status                    |
| Approval system     | Allow analysts to approve authorized actions  |
| Audit history       | Record analyst decisions and actions          |
| Statistics          | Monitor alerts and false positives            |

For security, the approval system must authenticate analysts, enforce role-based permissions and log every action. Never allow DeepSeek to execute shell commands or security actions directly.

# **12. Beginner deployment checklist**

Use this checklist to track your progress.

**Installation progress**

# **0/11**

Prepare Ubuntu Server 24.04

Install Docker and Docker Compose

Download and extract the AI SOC project

Create the .env configuration file

Configure the DeepSeek API key

Start FastAPI and Redis

Test the API health endpoint

Connect Wazuh Manager

Send a simulated security alert

Verify the DeepSeek analysis

Retrieve the stored incident

Reset checklist

**My recommendation:** Do not start with automatic blocking or endpoint isolation. First make sure Wazuh sends alerts correctly, DeepSeek analyzes them accurately, and Redis stores the results. Then build the analyst approval dashboard and controlled response mechanism.

This will give you a solid foundation for a professional AI-powered SOC.
