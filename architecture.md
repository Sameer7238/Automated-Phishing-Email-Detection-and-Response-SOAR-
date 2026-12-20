# System Architecture

## 1. Architecture Overview

The phishing detection workflow follows an automated pipeline that monitors incoming emails, extracts URLs, analyzes their reputation, and sends security notifications.

## 2. Workflow Components

### Step 1: Email Monitoring
The Gmail Trigger node monitors incoming emails from the configured Gmail label.

### Step 2: URL Extraction
The Edit Fields / Code node processes email data and extracts URLs from the email content.

### Step 3: URL Reputation Analysis
The HTTP Request node sends extracted URLs for analysis using the VirusTotal API.

### Step 4: Threat Evaluation
The IF node evaluates the VirusTotal analysis results using the malicious detection statistics.

### Step 5: Automated Notifications
Based on the evaluation:

- **Malicious URL:** Telegram sends a phishing alert.
- **Clean URL:** Telegram sends a notification indicating that no malicious detection was reported.

## 3. Architecture Flow

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Extract Email URLs]
    B --> C[VirusTotal API]
    C --> D{Malicious Detection?}
    D -->|Yes| E[Telegram Phishing Alert]
    D -->|No| F[Telegram Clean Notification]
```

## 4. Security Considerations

- API credentials are stored securely in n8n.
- Sensitive information should not be included in GitHub.
- VirusTotal results are used for URL reputation analysis.
- A clean VirusTotal result does not guarantee that a URL is completely safe.

## 5. Project Scope

This project focuses on automated phishing URL analysis and notification. It does not automatically quarantine emails or block malicious URLs.