# CyberDefenders - Phisher Lab Writeup

**Platform:** CyberDefenders  
**Category:** Email Analysis / SOC  
**Difficulty:** Easy  

## Overview
Analyzed a suspicious phishing email artifact (`.eml`) to extract header indicators, trace the sender IP, and identify malicious embedded links.

## Investigation Steps

1. **Header Analysis:**
   - Opened raw email headers to locate sender details and original relay path.
   - Verified spoofed sender domain against real originating IP.

2. **URL & Artifact Extraction:**
   - Isolated embedded hyperlinks in body.
   - Checked domain reputation and URL structure for phishing indicators.

## Findings & Key Indicators (IoCs)
- **Sender Domain:** `suspicious-domain.com`
- **Originating IP:** `192.0.2.1` (Spoofed header)
- **Malicious URL:** `http://phishing-landing-page.com/login`

## Conclusion
The email attempted a credential harvest by spoofing a legitimate service notification. Extracted IoCs can be used for blocklisting.