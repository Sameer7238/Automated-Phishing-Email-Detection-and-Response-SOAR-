# Automated Phishing Email Detection and Response (SOAR) 

## Project Overview

This project implements an automated phishing email detection and response workflow using n8n.

The workflow monitors incoming emails through Gmail, extracts URLs from email content, and analyzes their reputation using the VirusTotal API. Based on the analysis results, it sends automated security notifications through Telegram.

The main objective is to reduce manual effort in identifying suspicious email links and improve the initial phishing analysis process.

## Objectives

- Automate email monitoring and processing.
- Extract URLs from incoming email content.
- Analyze URL reputation using VirusTotal.
- Identify potentially malicious URLs.
- Send automated Telegram notifications based on analysis results.

## Technologies Used
- Gmail Trigger – Monitors incoming emails and retrieves email data.
- n8n – Workflow automation
- VirusTotal API – URL reputation analysis
- Telegram Bot API – Security notifications