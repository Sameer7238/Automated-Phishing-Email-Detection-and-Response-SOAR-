# Automated Phishing Email Detection and Response (SOAR) 

## Project Overview

This project uses n8n to automate the initial analysis of emails received through Gmail. It extracts URLs from incoming emails, checks URL reputation using the VirusTotal API, and sends notifications through a Telegram bot based on the analysis result.

## Workflow Components

The workflow consists of the following 9 nodes:

| No. | Node | Purpose |
|---|---|---|
| 1 | Gmail Trigger | Monitors incoming emails with the configured Gmail label. |
| 2 | Edit Fields | Prepares and organizes the email data required by the workflow. |
| 3 | Extracting URLs (Code) | Uses JavaScript to extract URLs from the email content. |
| 4 | Sending Request to VT (HTTP Request) | Submits the extracted URL to the VirusTotal API for analysis. |
| 5 | Wait | Pauses the workflow before retrieving the analysis result. |
| 6 | Getting Scanned Data from VT (HTTP Request) | Retrieves the URL analysis report from VirusTotal. |
| 7 | IF | Checks the malicious detection count returned by VirusTotal. |
| 8 | If Malicious (Telegram) | Sends a Telegram notification when the URL has malicious detections. |
| 9 | If It Is Not Malicious (Telegram) | Sends a Telegram notification when the malicious detection count is zero. |


## Technologies Used

- **n8n:** Workflow automation and orchestration.
- **Gmail Trigger:** Incoming email monitoring.
- **JavaScript:** URL extraction and data processing.
- **VirusTotal API:** URL reputation analysis.
- **Telegram Bot API:** Automated security notifications.


### Future Improvements

Scan multiple URLs.

Add scan-status verification.

Integrate more threat intelligence sources.

# Author

Developed as a cybersecurity automation learning project.