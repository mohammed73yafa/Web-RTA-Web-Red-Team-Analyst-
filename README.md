# 🛡️ Web-RTA | Web Red Team Analyst


<div align="center">

# 🕷️ WEB-RTA
### Web Red Team Analyst

**Web Application Penetration Testing | Practical Exam Write-up**

<img src="https://img.shields.io/badge/CyberWarFare_Labs-Web--RTA-00C853?style=for-the-badge" />
<img src="https://img.shields.io/badge/Exam-Practical-111111?style=for-the-badge" />
<img src="https://img.shields.io/badge/Methodology-Black--Box-111111?style=for-the-badge" />

</div>

```text
                 /\                 /\
                /  \    .---.       /  \
               /    \  /     \     /    \
              /      \/  🕷️  \/      \
             /       / \     / \       \
            /_______/___\___/___\_______\
```

## About This Project

This repository documents my practical experience and technical findings during the **Web Red Team Analyst (Web-RTA)** certification examination by **CyberWarFare Labs**.

The examination involved performing black-box penetration testing against two web applications, focusing on identifying, analyzing, and exploiting real-world web application security vulnerabilities.

Throughout the assessment, I explored different attack surfaces, investigated authentication mechanisms, analyzed HTTP requests and responses, and documented the exploitation process and findings.

The write-up covers practical techniques commonly encountered in **Web Application Security, Web Penetration Testing, and Red Team Operations**.

---

##  Certification

Successfully completed the **Web Red Team Analyst (Web-RTA)** certification offered by **CyberWarFare Labs**.

The certification evaluates practical skills in identifying and exploiting web application vulnerabilities through a black-box testing methodology.

<p align="center">
  <img src="certificate.png" alt="CyberWarFare Labs Web-RTA Certification" width="750"/>
</p>




---

##  Exam Overview

| Category | Details |
|---|---|
| Certification | Web Red Team Analyst (Web-RTA) |
| Provider | CyberWarFare Labs |
| Exam Type | Practical |
| Methodology | Black-Box Testing |
| Target Applications | 2 Web Applications |


##  Topics Covered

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

##  Write-up Contents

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



## 4. XXE – XML External Entity Injection

After gaining access to the administrator dashboard, I explored the available functionality and discovered an **Update Event** feature.

The event information was structured in XML format. An example of the event data was:

```xml
<event>
  <title>Masquerade Ball</title>
  <description>Super Fun Event</description>
  <happening_at>2051-12-31 10:00</happening_at>
  <visibility>user</visibility>
</event>
```

Since the application processed XML input, I investigated whether its XML parser was vulnerable to **XML External Entity (XXE) Injection**.

### XXE Payload

I modified the XML document by adding a DOCTYPE declaration and defining an external entity pointing to `/etc/passwd`.

The following payload was submitted through the Update Event functionality:

```xml
<?xml version="1.0"?>
<!DOCTYPE event [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<event>
  <title>&xxe;</title>
  <description>Super Fun Event</description>
  <happening_at>2051-12-31 10:00</happening_at>
  <visibility>user</visibility>
</event>
```

![XXE Payload](xxe-payload.png)

### Exploitation Result

The application processed the external entity and returned the contents of the server's `/etc/passwd` file inside the event's XML response.

This confirmed that the application was vulnerable to XXE and allowed local file disclosure.

![XXE Response - Retrieved /etc/passwd](xxe-passwd.png)



Among the returned system accounts, I found the following entry:

```text
flag:x:1001:1001:Not there yet Seek out client and go for login:/tmp:/bin/false
```

This entire line was the **flag and the answer to Question 10**.

It also contained an important hint in the account description:

```text
Not there yet Seek out client and go for login
```

This hint guided me toward the client login endpoint in Web Application 02.



The account name was `flag`, while its description contained the message:

```text
Not there yet Seek out client and go for login
```

The message indicated that the next step was to look for a client login endpoint in the second web application.

This clue later guided me toward discovering `/client/login` in Web Application 02.



## 5. SSRF – Check Outage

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



# Web Application 02

## 1. Reconnaissance – Login Endpoint Discovery

After moving to the second target application, navigating to its root URL returned a `404 Not Found` response.

Instead of performing directory enumeration, I followed the clue discovered during the XXE exploitation in Web Application 01:

`Not there yet Seek out client and go for login`

Based on this hint, I navigated to the following endpoint:

```text
/client/login
```

The endpoint revealed the client login page and provided the starting point for exploring the application's authentication flow.

This was the answer to **Question 14**.

![Client Login Page](webapp02-login.png)



## 2. OAuth Authentication Flow

After discovering the login endpoint, I accessed the client application and found an option labeled:

**Login with OAuth**

Clicking this option initiated the OAuth authorization flow and redirected me to:

```http
GET /oauth/authorize?client_id=client_1337&redirect_url=http://TARGET:PORT/client/authorize_callback&scope=read
```

While inspecting the authorization request, I identified two important parameters:

- `client_id`: The value was `client_1337`, which answered **Question 15**.
- `scope`: Initially set to `read`.

I then modified the scope parameter:

```http
scope=admin
```

This was the first step in testing OAuth scope manipulation.

![OAuth Authorization Request](oauth-authorization.png)

## 3. Client Authentication – Credential Reuse

After modifying the authorization request, the application redirected me to:

```text
/oauth/userlogin
```

This page requested a username and password.

I used the credentials discovered during the SSRF exploitation in Web Application 01.

After submitting the credentials, the application redirected me to the OAuth consent page.

This demonstrated how credentials obtained from the first application could be used to authenticate to the second application.

## 4. OAuth Scope Manipulation

The application displayed a consent page showing the requested permissions.

The request initially contained:

```http
GET /oauth/consent?client_id=client_1337&scope=read
```

I modified the `scope` parameter again:

```http
scope=admin
```

The consent page then displayed:

```text
Client client_1337 requests scopes: admin
```

I clicked **Allow** to continue.

The application subsequently sent a POST request:

```http
POST /oauth/consent?client_id=client_1337&scope=read
```

I modified the scope parameter in this request as well:

```http
scope=admin
```

After forwarding the modified request, the application redirected me to the OTP verification page:

```text
/oauth/otp
```

![OAuth Admin Scope Consent](oauth-consent.png)

## 5. OTP Brute Force – Burp Suite Intruder

The OTP verification page requested a three-digit verification code.

Based on the input field, I identified that the expected code consisted of three digits.

I used **Burp Suite Intruder** to automate testing of the possible OTP values.

### Intruder Configuration

The attack was configured as follows:

| Setting | Value |
|---|---|
| Payload Position | OTP Parameter |
| Payload Type | Numbers |
| Number Range | 100–999 |
| Total Possible Values | 900 |

I configured Intruder to generate numbers from `100` to `999` and monitored the server responses.

During the attack, one of the responses returned HTTP status code:

```http
HTTP/1.1 302 Found
```

This different response indicated a potentially valid OTP.

I used the corresponding code in the application's OTP verification page.

![Burp Suite Intruder OTP Attack](otp-intruder.png)

## 6. Administrator Dashboard Access

After submitting the valid OTP, the application successfully completed the OAuth authentication flow and redirected me to the administrator dashboard.

From the dashboard, I navigated to the admin panel and explored the available user information.

I located the user named **Bob**, whose financial information was displayed in the administrative interface.

This allowed me to identify the information requested in **Question 16**:

**What is Bob's Credit Card number?**

![Administrator Dashboard](webapp02-admin.png)

---

**End of Web Application 02 documentation.**


---

##  Disclaimer

This repository is intended for educational and knowledge-sharing purposes.

All security testing and exploitation activities documented in this write-up were performed within the authorized CyberWarFare Labs Web-RTA examination environment.

No unauthorized systems were targeted.

---

##  About Me

**Mohammed Sami**

Cybersecurity student , interested in Web Application Security, Penetration Testing, and Red Team Operations.

I enjoy discovering security vulnerabilities, analyzing web applications, performing practical security assessments, and documenting my technical journey.

Currently focused on strengthening my skills in offensive security and web penetration testing.

###  Connect With Me

- **LinkedIn:** [Mohammed Sami](https://www.linkedin.com/in/mohammedyafa/)
- **GitHub:** [mohammed73yafa](https://github.com/mohammed73yafa/)

---

<div align="center">

### 🕷️ Keep Learning. Keep Hacking. Keep Exploring.

**Reconnaissance | Exploitation | Analysis | Documentation**

</div>

