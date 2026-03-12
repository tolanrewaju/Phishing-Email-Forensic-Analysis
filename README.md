# Phishing-Email-Forensic-Analysis
Phishing Email Forensics Report Cryptocurrency / XRP Reward Scam — Email Header and Domain Analysis
# 🔍 Phishing Email Forensics – XRP/Ripple Impersonation Analysis

A structured forensic investigation of a phishing email impersonating the Ripple (XRP) team,
conducted in a sandboxed Kali Linux environment.

## 📋 Overview

This project documents a step-by-step analysis of a real phishing email sample (`sample-377.eml`)
collected from a phishing pot. The investigation covers header analysis, sender authentication
evaluation, URL threat intelligence, IP reputation checks, and firewall-level mitigation.

## 🔎 What Was Analyzed

| Parameter | Finding |
|-----------|---------|
| **URL** | `organicfoodnco.com` — 0/94 detections on VirusTotal |
| **Sender IP** | `117.102.252.75` — Jakarta, Indonesia (Padi Internet PT) |
| **SPF** | `none` — no authorized sender hosts published |
| **DKIM** | `pass` — signed by `sanggraha.co.id` (unrelated to Ripple) |
| **DMARC** | `bestguesspass, action=none` — no enforcement policy |
| **From** | `Ripple Team <xrpl@sanggraha.co.id>` — display name spoofing |
| **Return-Path** | `office709@sanggraha.co.id` — mismatched from From address |

## 🛠️ Tools Used

- **Kali Linux** — sandboxed analysis environment
- **Mozilla Thunderbird** — email rendering and inspection
- **Mousepad** — raw `.eml` header examination
- **VirusTotal** — URL and domain threat intelligence
- **AbuseIPDB** — sender IP reputation lookup
- **Microsoft Defender Firewall** — IP blocking mitigation

## 📁 Repository Contents

- `Phishing_Forensics_Report_XRP.docx` — Full forensic report with findings and screenshots
- `sample-377.eml` *(not included — sensitive)* — Original phishing email sample

## ⚠️ Disclaimer

All analysis was conducted in an isolated virtual machine for educational and research purposes
only. No malicious links were clicked or executed.
