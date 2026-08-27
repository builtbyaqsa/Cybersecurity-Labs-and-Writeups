# TryHackMe - OWASP Top 10 (2025): IAAA Failures Writeup

**Platform:** TryHackMe  
**Category:** Web Application Security / Application Security  
**Difficulty:** Easy  

## Overview
Walkthrough and practical notes for the **OWASP Top 10 2025: IAAA Failures** room on TryHackMe. Focused on understanding vulnerabilities related to Identification, Authentication, Authorization, and Accountability (IAAA).

## Key Learnings & Concepts Covered
- **Identification & Authentication Failures (A07):** Examined weak password policies, missing multi-factor authentication checks, and broken session management logic.
- **Broken Access Control (A01):** Tested horizontal and vertical privilege escalation scenarios where authorization checks were missing.
- **Security Logging and Monitoring Failures (A09):** Looked at how insufficient audit logging prevents detection of unauthorized access attempts.

## Takeaways & Prevention
- Always enforce strict session termination and secure token validation on the backend.
- Enforce role-based access control (RBAC) at the server level rather than relying on client-side logic.
- Log sensitive authentication events to maintain an audit trail for incident analysis.