# 🔐 Security Incident Report — yummyrecipesforme.com

> **Role:** Cybersecurity Analyst  
> **Tool Used:** `tcpdump`  
> **Type of Attack:** Brute Force + Malicious Redirect (DNS/HTTP)  
> **Date of Analysis:** 2026-05-25

---

## 📖 Scenario

You are a cybersecurity analyst for **yummyrecipesforme.com**, a website that sells recipes and cookbooks.

A **former employee (hacker)** decided to attack the website with the following steps:

1. Executed a **Brute Force attack** on the admin panel by repeatedly entering known default passwords
2. Successfully guessed the correct password and **gained access to the admin panel**
3. **Embedded malicious JavaScript** in the website's source code that prompted visitors to download and run an executable file
4. **Changed the admin password** to lock out the real owner
5. The malicious file, when run, **redirected users** from `yummyrecipesforme.com` to `greatrecipesforme.com` — a fake site containing malware

### 📢 How the Incident Was Discovered

Several customers emailed the helpdesk complaining that:
- The website prompted them to download a file to access free recipes
- After running the file, the website URL changed
- Their computers began **running slowly** (sign of malware infection)

The website owner tried to log in to the admin panel but **could not** — the password had been changed.

### 🔬 Investigation

A sandbox environment was created to safely observe the suspicious behavior using `tcpdump`. The analyst visited `yummyrecipesforme.com` and accepted the download prompt. The browser was then **automatically redirected** to `greatrecipesforme.com`.

A senior analyst confirmed that **JavaScript code had been injected** into the source code to trigger the download and redirect.

---

## 🗺️ Attack Flow

```
Hacker
  │
  ├──[Brute Force]──► Admin Panel (default password guessed)
  │                       │
  │                       └──► Injected malicious JavaScript
  │                       └──► Changed admin password
  │
Victim visits yummyrecipesforme.com
  │
  ├──[DNS]──► dns.google.domain ──► 203.0.113.22
  ├──[HTTP GET]──► yummyrecipesforme.com
  │                   │
  │                   └──► Malware download triggered ⚠️
  │                   └──► Redirect to greatrecipesforme.com ⚠️
  │
  ├──[DNS]──► dns.google.domain ──► 192.0.2.17
  └──[HTTP]──► greatrecipesforme.com ⚠️ MALWARE SITE
                   │
                   └──► <large volume of malicious traffic>
```

---

## Section 1: Network Protocols Involved

| Protocol | Port | Role in the Incident |
|----------|------|----------------------|
| **DNS** | 53 | Resolved domain names to IP addresses (both legitimate and malicious sites) |
| **HTTP** | 80 | Used for all web communication — unencrypted, allowing the attack to succeed |

> ⚠️ The use of **HTTP instead of HTTPS** meant all traffic was in **plain text**, making interception and injection possible.

---

## Section 2: Incident Documentation

### 🕐 Timeline (from tcpdump logs)

**14:18:32** — Browser sends DNS query to `dns.google.domain` for `yummyrecipesforme.com`  
→ DNS replies: **`203.0.113.22`**

**14:18:36** — TCP 3-Way Handshake initiated with `yummyrecipesforme.com` on **port 80**:

```
your.machine  →  SYN      →  yummyrecipesforme.com
your.machine  ←  SYN-ACK  ←  yummyrecipesforme.com
your.machine  →  ACK      →  yummyrecipesforme.com
your.machine  →  HTTP GET →  yummyrecipesforme.com
```

**14:18:36** — Malicious JavaScript on the page **triggers a file download**

**14:20:32** — Without user action, browser sends a new DNS query for `greatrecipesforme.com`  
→ DNS replies: **`192.0.2.17`**

**14:25:29** — TCP connection established with `greatrecipesforme.com` on **port 80**:

```
your.machine  →  SYN      →  greatrecipesforme.com ⚠️
your.machine  ←  SYN-ACK  ←  greatrecipesforme.com ⚠️
your.machine  →  ACK      →  greatrecipesforme.com ⚠️
your.machine  →  HTTP GET →  greatrecipesforme.com ⚠️

...<a lot of traffic on port 80>...
```

### 🔍 Root Cause Analysis

| Factor | Detail |
|--------|--------|
| **Initial vulnerability** | Admin password was left as the default |
| **Attack method** | Brute Force — no lockout policy existed |
| **Malware delivery** | Injected JavaScript prompted file download |
| **Redirect mechanism** | Downloaded script redirected browser to malicious site |
| **Protocol weakness** | HTTP (unencrypted) allowed easy traffic manipulation |

---

## Section 3: Remediation for Brute Force Attacks

### ✅ Primary Recommendation: Multi-Factor Authentication (MFA)

Implement **MFA** on all administrative accounts so that even if a password is compromised, the attacker **cannot access the account** without a second verification factor (e.g., authenticator app, SMS code).

### 🛡️ Additional Security Measures

| Measure | Description |
|---------|-------------|
| **Change Default Passwords** | Never use default credentials — enforce strong unique passwords immediately |
| **Account Lockout Policy** | Lock accounts after 3–5 failed login attempts |
| **Rate Limiting** | Block or throttle IPs making repeated login requests |
| **CAPTCHA** | Prevent automated brute force tools |
| **HTTPS Enforcement** | Encrypt all traffic to prevent injection and interception |
| **Source Code Monitoring** | Regularly audit website source code for unauthorized changes |
| **Principle of Least Privilege** | Limit who has admin access |

---

## 📚 Key Takeaways

- **Default passwords are dangerous** — always change them immediately
- **No lockout policy = open door** for brute force attacks
- **HTTP is insecure** — always use HTTPS in production
- **Monitor your source code** — injected scripts can go unnoticed
- **MFA is essential** for any administrative access

---

## 🧰 Tools Used

- `tcpdump` — Network protocol analyzer used to capture and analyze traffic
- Sandbox environment — Used to safely execute and observe malicious behavior

---

*This report was created as part of a cybersecurity training exercise based on the Google Cybersecurity Certificate / CompTIA Security+ curriculum.*
