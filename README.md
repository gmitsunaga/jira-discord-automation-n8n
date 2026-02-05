# Jira → Discord Automation (n8n)

This project contains an automation workflow built with **n8n** that integrates Jira Cloud with Discord.
The workflow monitors open Jira tickets and reports relevant updates to a Discord channel.

It was originally developed for internal team usage to improve visibility over operational issues.

---

## 🔧 Workflow Overview

The automation performs the following steps:

1. Queries Jira Cloud API for open tickets
2. Applies basic filtering and formatting
3. Sends summarized information to a Discord channel

Authentication is handled via Jira API tokens.
All sensitive data has been removed from this repository.

---

## 🧱 Architecture

- Automation platform: n8n
- Issue tracking: Jira Cloud (Atlassian API)
- Notification channel: Discord
- Authentication: API Token

---

## ▶️ How to Use

1. Import `workflow.json` into an n8n instance
2. Configure Jira credentials (API token)
3. Configure Discord webhook
4. Adjust filters or scheduling as needed

---

## 💡 Possible Improvements

- Add error handling and retries
- Support multiple projects or filters
- Add persistence for historical tracking
- Improve message formatting and aggregation
