## Architecture Diagram

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Edit Fields]
    B --> C[Extracting URLs - Code]
    C --> D[Send URL to VirusTotal]
    D --> E[Wait]
    E --> F[Retrieve VirusTotal Analysis]
    F --> G{IF: Malicious Count}

    G -->|Greater than 0| H[Malicious Alert - Telegram]
    G -->|Equal to 0| I[Zero Malicious Detections - Telegram]
```

## Workflow Execution
![alt text](<Screenshots/Phishing automation workflow.png>)
### Step 1: Email Monitoring
The Gmail Trigger monitors emails received under the configured Gmail label.

### Step 2: Email Data Preparation
The Edit Fields node prepares the required email information for further processing.

### Step 3: URL Extraction
The Code node uses JavaScript to extract URLs from the email content.

### Step 4: VirusTotal URL Submission
The HTTP Request node submits the extracted URL to the VirusTotal API for reputation analysis.

### Step 5: Wait
The Wait node pauses execution before the workflow requests the analysis report.

### Step 6: Retrieve Analysis Results
Another HTTP Request node retrieves the analysis data from VirusTotal.

### Step 7: Conditional Evaluation
The IF node checks the `data.attributes.stats.malicious` value.

- If the value is greater than zero, the workflow follows the malicious-alert branch.
- If the value is zero, the workflow follows the zero-malicious-detections branch.

### Step 8: Telegram Notifications
Based on the IF node result, the appropriate Telegram node sends a notification.

![alt text](<Screenshots/Telegram alert.png>)