# n8n LinkedIn Automation Workflow

![n8n](https://img.shields.io/badge/n8n-2.10.0-orange?style=flat-square&logo=n8n)
![Docker](https://img.shields.io/badge/Docker-containerised-2496ED?style=flat-square&logo=docker)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI_Powered-4285F4?style=flat-square&logo=google)
![Gmail](https://img.shields.io/badge/Gmail-Delivery-EA4335?style=flat-square&logo=gmail)
![GitHub API](https://img.shields.io/badge/GitHub_API-Integrated-181717?style=flat-square&logo=github)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Logged-34A853?style=flat-square&logo=googlesheets)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

> An automated workflow built with n8n that fetches GitHub repository data every two days, generates a tailored LinkedIn post using Google Gemini AI, delivers it via email for manual review, and logs every entry to Google Sheets. Designed to maintain a consistent developer presence on LinkedIn with zero ongoing effort.

---

## Table of Contents

- [Overview](#overview)
- [Workflow Architecture](#workflow-architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Workflow Nodes](#workflow-nodes)
- [Environment Variables](#environment-variables)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

Maintaining a consistent LinkedIn presence as a developer is time-consuming. This workflow automates the content generation process by pulling live data directly from my GitHub repositories — including README content — and using Google Gemini to produce a contextually rich, human-sounding LinkedIn post. The post is emailed to you for review before I publish, keeping me in full control of what goes live.

---

## Workflow Architecture

```
Schedule Trigger (every 2 days)
        │
        ▼
HTTP Request ── Fetch GitHub Repositories
        │
        ▼
Code Node ────── Select Repo + Assign Writing Style
        │
        ▼
HTTP Request ── Fetch Raw README Content
        │
        ▼
Code Node ────── Decode Base64 README
        │
        ▼
Google Gemini ── Generate LinkedIn Post
        │
        ▼
Gmail ─────────── Email Post for Review
        │
        ▼
Google Sheets ── Log Entry (date, repo, style, post)
```

---

## Features

- Fully automated scheduling — runs every two days without manual intervention
- Pulls live repository metadata and raw README content via the GitHub API
- Rotates through seven distinct writing styles to ensure post variety
- Uses Google Gemini (`gemini-1.5-flash`) for fast, cost-effective AI generation
- Delivers the generated post to your inbox for review before publishing
- Logs all generated posts to Google Sheets for audit and history tracking
- Containerised with Docker for persistent, background execution

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running
- A [GitHub Personal Access Token](https://github.com/settings/tokens) with `repo` scope
- A [Google Gemini API Key](https://aistudio.google.com) (free tier)
- A Google account with Gmail and Google Sheets APIs enabled via [Google Cloud Console](https://console.cloud.google.com)
- An OAuth 2.0 Client ID and Secret from Google Cloud

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. Start n8n via Docker

```bash
docker run -d --restart unless-stopped \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  -e N8N_SECURE_COOKIE=false \
  docker.n8n.io/n8nio/n8n
```

### 3. Open n8n

Navigate to [http://localhost:5678](http://localhost:5678) and create an account.

### 4. Import the workflow

1. In n8n, click **Add Workflow** then **Import from File**
2. Select the `workflow.json` file from this repository
3. Proceed to configuration below

---

## Configuration

### GitHub
- Generate a Personal Access Token at **GitHub → Settings → Developer Settings → Personal Access Tokens (Classic)**
- Required scope: `repo`
- Add as a header in the HTTP Request node: `Authorization: Bearer YOUR_TOKEN`

### Google Gemini
- Obtain a free API key at [aistudio.google.com](https://aistudio.google.com)
- Add credentials in the Gemini node within n8n

### Gmail and Google Sheets
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a project and enable **Gmail API**, **Google Sheets API**, and **Google Drive API**
3. Create an **OAuth 2.0 Client ID** (Web Application type)
4. Set the redirect URI to: `http://localhost:5678/rest/oauth2-credential/callback`
5. Add your Google account as a test user under **OAuth Consent Screen**
6. Enter the Client ID and Secret into the Gmail and Google Sheets credential nodes in n8n

---

## Usage

Once the workflow is imported, credentials are configured, and the workflow is published:

- The workflow will trigger automatically every two days
- You will receive an email with a ready-to-post LinkedIn article
- Review, edit if desired, and post manually to LinkedIn
- Each post is automatically logged to your Google Sheet

To trigger the workflow manually at any time, open the workflow in n8n and click **Execute Workflow**.

---

## Workflow Nodes

| Node | Type | Purpose |
|---|---|---|
| Schedule Trigger | Trigger | Fires every 2 days |
| HTTP Request | Action | Fetches GitHub repo list |
| Code in JavaScript | Transform | Selects repo and writing style |
| Get README | Action | Fetches raw README via GitHub API |
| Decode README | Transform | Decodes base64 README content |
| Gemini | AI | Generates LinkedIn post |
| Gmail | Action | Emails post for review |
| Google Sheets | Action | Logs post to spreadsheet |

---

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `N8N_SECURE_COOKIE` | Disable secure cookie for local HTTP | `false` |

---

## Roadmap

- Add Google Sheets lookup to prevent duplicate repo posts
- Generate an accompanying image prompt for each post
- Add a parallel branch for a shortened Twitter/X version
- Move hosting to a cloud VM for 24/7 execution independent of local machine

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
