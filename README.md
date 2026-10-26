# GitHub Uptime Monitor & Alert System ⚡

A lightweight, serverless system health monitor built entirely on **Python** and **GitHub Actions**. Automatically pings target web services/APIs on a cron schedule, logs historical response metrics, and dispatches real-time webhook notifications to Discord or Slack upon service outages.

---

## 🌟 Features

* **Zero Server Overhead:** Runs entirely on free GitHub Actions infrastructure (no hosting or paid server required).
* **Automated Periodic Checks:** Configured cron schedules trigger health pings every 5–15 minutes.
* **Smart Alerting:** Instant notifications via Webhooks (Discord/Slack/Telegram) when an endpoint returns non-2xx status codes or times out.
* **Repository Keep-Alive:** Built-in workflow prevents GitHub from disabling cron schedules on inactive repositories after 60 days.
* **Lightweight Dependencies:** Minimal setup footprint requiring only Python 3 and standard requests libraries.

---

## 📂 Repository Structure

```text
github-uptime-monitor/
├── .github/
│   └── workflows/
│       ├── uptime.yml      # Cron workflow executing period health checks
│       └── keepalive.yml   # Prevents GitHub workflow auto-cancellation
├── monitor.py              # Core Python script executing HTTP pings & webhooks
├── requirements.txt        # Python package dependencies
└── README.md               # Documentation & setup guide
```

---

## 🚀 Quick Start & Setup

### 1. Repository Setup
1. Fork or clone this repository to your GitHub account.
2. Ensure the repository visibility is set according to your preference (Works on both **Public** and **Private** repos).

### 2. Configure Environment Secrets
Navigate to your repository on GitHub: **Settings** $\rightarrow$ **Secrets and variables** $\rightarrow$ **Actions** $\rightarrow$ **New repository secret**.

Add the following secrets:

| Secret Name | Required | Description | Example |
| :--- | :---: | :--- | :--- |
| `TARGET_URLS` | **Yes** | Comma-separated list of URLs to monitor | `https://api.example.com,https://example.com` |
| `DISCORD_WEBHOOK_URL` | Optional | Discord Webhook URL for outage notifications | `https://discord.com/api/webhooks/...` |
| `SLACK_WEBHOOK_URL` | Optional | Slack Incoming Webhook URL for alerting | `https://hooks.slack.com/services/...` |

---

## 💻 Local Development & Testing

To test the monitoring logic locally on your machine before committing:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/github-uptime-monitor.git
   cd github-uptime-monitor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the script locally:**
   ```bash
   export TARGET_URLS="https://httpbin.org/status/200,https://httpbin.org/status/500"
   export DISCORD_WEBHOOK_URL="your_webhook_url_here"
   python monitor.py
   ```

---

## ⚙️ How It Works

1. **Cron Trigger:** `uptime.yml` runs on GitHub Actions infrastructure according to the scheduled expression (e.g., `*/15 * * * *`).
2. **Ping Execution:** `monitor.py` iterates through each endpoint in `TARGET_URLS`, making non-blocking HTTP requests with timeout handling.
3. **Alert Dispatch:** If an endpoint fails (HTTP Status $\ge$ 400 or network connection timeout), an alert payload is dispatched to configured webhooks.
4. **Keep-Alive Protection:** `keepalive.yml` automatically triggers a dummy commit/action once a month to prevent GitHub from turning off scheduled workflows due to repository inactivity.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
