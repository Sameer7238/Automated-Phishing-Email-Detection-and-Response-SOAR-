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
