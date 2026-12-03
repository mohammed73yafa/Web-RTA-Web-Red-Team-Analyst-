# 🛡️ Web-RTA | Web Red Team Analyst

<p align="center">
  <img src="https://img.shields.io/badge/CyberWarFare%20Labs-Web--RTA-00C853?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Exam-Practical-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Approach-Black--Box-111111?style=for-the-badge" />
</p>

<p align="center">
  <b>Web Application Penetration Testing</b>
  <br>
  Practical Examination Write-up
</p>

---

## 🏆 Certification

Successfully completed the **Web Red Team Analyst (Web-RTA)** certification offered by **CyberWarFare Labs**.

The certification focuses on practical web application penetration testing using a black-box approach, where candidates assess web applications, identify security weaknesses, and exploit vulnerabilities.

<p align="center">
  <img src="certificate.png" alt="Web-RTA Certificate" width="750"/>
</p>

---

## 🎯 Exam Overview

| Category | Details |
|---|---|
| Certification | Web Red Team Analyst (Web-RTA) |
| Provider | CyberWarFare Labs |
| Exam Type | Practical |
| Methodology | Black-Box Testing |
| Target Applications | 2 Web Applications |


## 🔍 Topics Covered

- Web Application Reconnaissance
- Authentication and Authorization
- JWT Security
- SQL Injection (SQLi)
- XML External Entity (XXE)
- Server-Side Request Forgery (SSRF)
- Insecure Direct Object References (IDOR)
- OAuth Misconfigurations
- OTP Security

## 🛠️ Tools Used

- **Burp Suite** – Intercepting and analyzing HTTP requests.
- **JWT Editor** – Inspecting and manipulating JWT tokens through Burp Suite.
- **Gobuster** – Directory and endpoint enumeration.

---

## 📑 Write-up Contents

# Web Application 01

## 1. Reconnaissance – Directory Enumeration

The first step was performing directory and endpoint enumeration using **Gobuster** to discover accessible paths within the target web application.

Command used:

```bash
gobuster dir -u http://TARGET:PORT -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

The scan revealed several interesting endpoints, including:

- `/login`
- `/dashboard`

The login page contained a username and password form protected by a mathematical CAPTCHA. Since the CAPTCHA required solving a calculation for each login attempt, traditional password guessing was not a suitable approach.

Instead of focusing on brute force, I decided to investigate the discovered dashboard endpoint.

![Gobuster Directory Enumeration](gobuster-scan.png)

## 2. Dashboard Access – JWT Manipulation

After navigating to `/dashboard`, I inspected the application's HTTP traffic using **Burp Suite**.

I discovered a JWT stored in the application's cookies. Using the **JWT Editor extension** in Burp Suite, I examined its header and payload.

The decoded token contained the following information:

```json
{
  "alg": "none",
  "typ": "JWT",
  "sub": "anonymous",
  "role": "anonymous"
}
```

The token revealed that the application was using the `none` algorithm, indicating a potential weakness in JWT signature verification.

Initially, accessing the dashboard resulted in a redirect to the login page.

I modified the `role` value from `anonymous` to `user` using JWT Editor and updated the token in the request.

After refreshing the dashboard, the application displayed events available to authenticated users with the `user` role.

![JWT Token Analysis](jwt-analysis.png)

### Event Information Discovery

The dashboard displayed event information, including the event name and the username of the person who created it.

This information was relevant to the examination questions and also provided a potential administrator username for further testing.

![Dashboard Events](dashboard-events.png)

## 3. SQL Injection – Administrator Login Bypass

After identifying the suspected administrator username from the event information, I returned to the login page to investigate the authentication mechanism.

I tested SQL Injection in the login form using the following payload:

```sql
notatypicalsysadmin' OR 1=1--
```

The application accepted the manipulated input and granted access to the administrator dashboard.

This demonstrated an SQL Injection vulnerability in the authentication mechanism, allowing authentication bypass.

![SQL Injection Login Bypass](sql-injection.png)

---

## 4. SSRF – Check Outage

After gaining access to the administrator dashboard, I explored the available application features and navigated to **Check Outage → Check Our Status**.

The application provided a service status checking feature that allowed a URL to be submitted through a field named `Service URL`.

This functionality was used to investigate the application's interaction with internal services.

### Internal Service Discovery

The application exposed information about an internal service running on localhost:

```text
http://127.0.0.1:8000/health
```

This indicated that the application was interacting with an internal service.

### SSRF Testing

I navigated to the `Fetch Status` section and located the `Service URL` input field and the `Fetch Secret` button.

First, I submitted the following URL:

```text
http://127.0.0.1:8000
```

The server responded with HTTP status code `418`.

I then URL-encoded the submitted address:

```text
http%3A%2F%2F127.0.0.1%3A8000
```

After submitting the encoded URL, the application returned an encoded response containing the label:

```text
hidden in layers
```

### Decoding the Response

The returned data was encoded in multiple layers:

1. Hexadecimal encoding.
2. Base64 encoding.

After decoding both layers, the original response revealed a username and password.

These credentials were important for the next stage of the examination.

![SSRF Fetch Status](ssrf-fetch-status.png)

![Decoded SSRF Response](ssrf-decoded-response.png)

---

**End of current Web Application 01 documentation.**

### Web Application 02
Practical testing methodology, vulnerability analysis, exploitation steps, and supporting screenshots.

---

## ⚠️ Disclaimer

This write-up is intended for educational purposes and documents my experience during the Web-RTA certification examination.

All testing activities were conducted within the authorized CyberWarFare Labs examination environment.

Sensitive information, credentials, and exact flag values are not disclosed.

---

<p align="center">
  <b>Reconnaissance | Exploitation | Analysis | Documentation</b>
</p>
