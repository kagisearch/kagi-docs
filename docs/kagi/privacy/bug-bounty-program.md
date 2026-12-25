# Bug Bounty Program

## Program Guidelines

1. You must use your own Kagi account when researching bugs.
2. Using third-party accounts without consent is strictly prohibited.
3. Manual testing only. Automated scanning tools are not permitted
4. Bugs and security concerns should be addressed to security@kagi.com
5. You should be the first person to report the bug to be entitled for a reward.
6. Compensation will be based on the severity of the bug finding.
7. Bug Bounty rewards will be paid by PayPal, Wise or Bank (if your bank supports
international money transfers) in U.S. dollars after the bug is fixed.
8. Security research should follow industry standards, and no legal actions should be initiated against
security researchers as long as they comply with this policy and guidelines.

## Submission Rules

1. Use one email address for all of your reports. If you send reports from several addresses or aliases, we will ignore those submissions and may stop accepting reports from you.
2. If several reports share the same root cause, only the first is eligible for a reward.
3. Only send issues you have reproduced yourself, and we encourage you to write the report yourself. We may close unverified or bulk submissions without a detailed reply.
4. Send your report as plain text in the email body, including the steps to reproduce. You can attach a PDF. Our mail server may reject archives and scripts. If your email bounces, send a short version and we'll tell you how to share the rest.

## Bounty Process

### Initial Report Submission

All security vulnerabilities must be reported to security@kagi.com with the following mandatory components:

- Detailed step-by-step reproduction instructions
- Technical description of the vulnerability
- Affected URLs, parameters, or endpoints
- Impact assessment and potential exploitation scenarios
- Environment details (browser, OS, etc.)


### Required Evidence

Your submission must include:

- Clear visual documentation (choose at least one):
  - Screenshots of the vulnerability
  - Screen recordings demonstrating the exploit
  - GIF demonstrations of the issue
  - Proof of concept code (if applicable)


### Validation Requirements

Before submission, ensure:

- The vulnerability is reproducible in a clean environment
- Multiple successful test confirmations are completed
- The issue is not related to cached data Tests are performed across different conditions to confirm consistency


### Review Process

Our security team will:

1. Acknowledge receipt within 24-48 hours
2. Perform initial triage to verify:
- Uniqueness of the report
- Current fix status
- Reproduction of the issue
3. Assess severity level according to the reward matrix
4. Communicate the assessed reward amount
5. Provide regular updates on fix progress


### Resolution & Reward

Upon successful resolution:

- Confirmation of fix implementation
- Verification request sent to reporter
- Payment is processed after fixed verification
- Case closure notification sent


## Reward Matrix

Bounty rewards are subject to assessment, depending on the severity of the report and the impact on users.

### High Severity ($500-$1,000)

- Remote Code Execution (RCE)
- Ability to execute arbitrary code on servers
- Command injection vulnerabilities
- File upload leading to code execution
- SQL Injection with data breach potential
- Access to sensitive database contents
- Ability to modify database records
- Database dump capabilities
- Authentication bypass affecting all users
- Complete bypass of login mechanisms
- Session prediction/manipulation
- Token forgery
- Production database access
- Direct database connection exposure
- Database credential exposure
- Backup file access
- Payment system vulnerabilities
- Price manipulation
- Transaction tampering
- Payment flow bypass

### Moderate Severity ($100-$500)

- Stored Cross-Site Scripting (XSS)
- Persistent payload execution
- Admin panel XSS
- Multi-user impact
- Server-Side Request Forgery (SSRF)
- Internal network access
- Cloud metadata access
- Service enumeration
- Local File Inclusion (LFI)
- Configuration file access
- Source code disclosure
- System file reading
- Privilege Escalation
- Horizontal privilege escalation
- Vertical privilege escalation
- Role manipulation

### Low Severity ($50-$100)

- Reflected XSS
- URL-based XSS
- Search parameter manipulation
- Form field injection
- Cross-Site Request Forgery (CSRF)
- State-changing actions
- Account modification
- Settings manipulation
- Information Disclosure
- Stack traces
- Version information
- Insecure Direct Object References
- Unauthorized resource access
- Parameter manipulation
- ID enumeration

## Exclusions

The following bugs are unlikely to be eligible for a bounty reward:

- DoS/DDoS attacks
- Brute force attempts
- Rate limiting issues
- Social engineering
- Physical security
- Self-XSS
- Scanner-generated reports
- Third-party vulnerabilities
- Password complexity issues
- DNS configuration issues
- Non-exploitable issues
- Clickjacking without impact
- CSRF on public actions
- Version number disclosure
- Path disclosure
- Missing nonmandatory DNS records
- Missing 2FA implementation
- Security Header Issues
- Known vulnerabilities in third-party or open-source components that were publicly disclosed or fixed upstream before your report

## Rewards

Here report our valid reports that we have rewared so far. We appreciate your contributions
that enhance the security and consistency of our services.

**Severus Stalin**

- Email: `***lin@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|HIGH|[Orion Browser] Arbitrary Javascript code Execution |$300|03-04-2025|
|HIGH|[Kagi Assistant] Improper Access Control on Shared Kagi Assistant's thread|$150|04-06-2025|
|MODERATE|[Orion Browser] Address Bar Impersonation |$100|07-04-2025|
|MODERATE|[Orion Browser] IDN Homograph Attack |$100|07-04-2025|
|MODERATE|[Orion Browser] XSS Attacks via JavaScript in href |$100|07-04-2025|
|MODERATE|[Orion Browser] UXSS Vulnerability in Orion Browser |$100|07-03-2025|
|MODERATE|[Orion Browser] Improper RTLO Rendering Affecting User Downloads |$100|05-03-2025|
|MODERATE|[Orion Browser] Improper Display of Source Information |$100|29-03-2025|
|MODERATE|[Orion Browser] XSS Attacks via Search URL Deeplink |$100|21-04-2025|
|MODERATE|[Orion Browser] XSS Attacks via Open URL Deeplink |$100|21-04-2025|
|MODERATE|[Orion Browser] Javascript Execution via DATA URI |$100|08-06-2025|
|LOW |[Kagi Docs] XSS in Kagi ChatBot |$50|22-03-2025|
|LOW |[Orion Browser] UXSS Vulnerability in Orion Browser |$50|13-03-2025|
|LOW|[Orion Browser] Addressing Spoofed URL Vulnerability in Browser Domain Display |$50|31-03-2025|
|LOW|[Orion Browser] Address Bar Impersonation Vulnerability via Data URI |$50|26-03-2025|
|LOW|[Orion Browser] Address Bar Impersonation Vulnerability via File URI |$50|18-04-2025|
|LOW|[Orion Browser] Unsafe URI Handling in href attribute causing XSS|$50|20-05-2025|
|LOW|[Orion Browser] Lack of Authentication on Private Tab Lock |$50|25-05-2025|
|LOW|[Orion Browser] Filename Spoofing via Right-to-Left Override (RLO) Character in Data URI Download |$100|26-06-2025|
|LOW|[Orion Browser] Improper URL Handling in iOS Share Sheet Leads to XSS |$100|04-07-2025|
|MEDIUM|[Orion Browser] Permission Request Spoofing via Embedded iFrame |$100|08-09-2025|
|LOW|[Orion Browser] JavaScript Bypass via Private Tab |50$|15-09-2025|
|LOW|[Orion Browser] JavaScript Bypass via Bookmarklets |80$|25-11-2025|
|LOW|[Orion Browser] Address bar spoofing via orion://notes/|$50|08-09-2025|
|LOW|[Orion Browser] XSS via invalid data URI handling|$50|12-09-2025|
|MODERATE|[Orion Browser] Domain spoofing via link preview titles|$120|13-04-2026|
|LOW|[Orion Browser] JavaScript URL execution leading to UXSS|$100|04-07-2026|


**Cheripally Sathwik**

- Email: `***832@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|HIGH|[Kagi Browser Extension] Npm package confusion |$250|10-03-2025|

**Vinit Lakra**

- Email: `***634@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Orion Browser, Android] - Task hijacking leads to account takeover |$100|07-03-2025|

**Prajit Sindhkar**

- Email: `***r01@gmail.com `
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Prism] CVE-2024-34351 - Sever Side Request Forgery |$100|24-02-2025|

**Joao Fonsaka**

- Email: `***aka@outlook.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Translate] Reflected XSS in Kagi Translate |$100|30-05-2025|

**Ranjeet**

- Email: `***ify@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi News] Unauthorized Access to Private Feed Details & Contents |$100|09-05-2025|
|MODERATE|[Kagi Assistant] Authentication broken on threads |$100|29-05-2025|
|MODERATE|[Kagi Android App] Invalid backup configuration|$200|09-06-2025|
|LOW|[Kagi Translate] Server Side Request Forgery on Kagi Translate |$50|30-05-2025|
|LOW|[Kagi Search] Oauth misconfiguration caused CSRF |$50|09-05-2025|

**Drough**

- Email: `***365@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Open redirection after logged in |$100|15-05-2025|

**Asim Delalic**

- Email: `***sim@delalic.me`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|HIGH|[Orion Browser] Git files leaking caused by server misconfiguration |$200|15-05-2025|

**Kaushik**

- Email: `***abu@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Zero] IAP misconfiguration for 0.kagi.com |$50|12-05-2025|

**Deepak Kumar**

- Email: `***532@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Search] XSS vulnerability in gift code page |$100|29-05-2025|


**Moch Azril**

- Email: `***.ti@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|HIGH|[Kagi Assistant] Assistant's access control broken |$150|28-05-2025|
|LOW|[Orion Browser] URL Spoof via JS prompt() modal dialog |$120|20-10-2025|
|LOW|[Orion Browser] Address bar spoofing via window.open() |$70|24-11-2025|
|LOW|[Orion Browser] URL spoofing in page loading component |$70|21-12-2025|
|LOW|[Orion Browser] UI deception via window-name reuse |$70|09-02-2026|
|LOW|[Orion Browser] URL spoofing via slow page loading on iOS |$50|09-05-2026|
|LOW|[Orion Browser] Filename and extension spoofing via RTLO|$50|12-09-2025|


**Syarif Muhammad Sajjad**

- Email: `***d07@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Orion Browser] Incorrect download filename|$100|17-06-2025|


**Jai Niresh J**

- Email: `***shj@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Assistant] Authentication broken on threads |$200|31-05-2025|


**Bharat Thakur**

- Email: `***790@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Orion Browser] Missing fullscreen warning allows UI spoofing |$100|17-09-2025|
|LOW|[Orion Browser] File-picker spoofing on Orion MacOS |$50|16-10-2025|
|LOW|[Orion Browser] Permission-jacking on Orion |$100|28-10-2025|
|MODERATE|[Orion Browser] Address bar spoofing through pop-up windows |$200|30-10-2025
|LOW|[Orion Browser] Timing-based JavaScript alert() UI spoofing |$50|25-11-2025|
|LOW|[Orion Browser] UI/address-bar spoofing via about:blank# |$80|18-12-2025|
|LOW|[Orion Browser] Adress bar spoofing through invalid scheme |$60|31-12-2025|
|LOW|[Orion Browser] UXSS via bookmarklet on MacOS and unsafe redirect/confirmation flow allows script execution in destination origin |$165|20-01-2026|
|LOW|[Orion Browser] External protocol / Permission prompt origin spoofing via delayed navigation |$50|17-03-2026|
|MODERATE|[Orion Browser] URL scheme origin spoofing|$100|04-09-2025|
|MODERATE|[Orion Browser] Address bar spoofing via file URLs|$100|04-09-2025|
|MODERATE|[Orion Browser] File picker origin spoofing|$100|04-09-2025|
|MODERATE|[Orion Browser] URL scheme execution via an iframe|$100|04-09-2025|
|MODERATE|[Orion Browser] Permission prompt bypass via keyboard input|$200|07-10-2025|
|MODERATE|[Orion Browser] Popup blocker bypass on macOS|$120|20-11-2025|
|LOW|[Orion Browser] Navigation hijacking via JavaScript popups|$50|25-11-2025|


**Umar Zaid Ridwan**

- Email: `***n11@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Orion Browser] RTLO characters override |$120|09-02-2026|
|LOW|[Orion Browser] Link preview spoofing via long URL encoding |$80|09-03-2026|
|LOW|[Orion Browser] Origin confusion in cross-device FIDO authentication|$90|04-07-2026|

**Duplicake**

- Email: `***kee@proton.me`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Summarizer] Hardcoded API key in compiled application |$120|30-12-2025|
|LOW|[Kagi Search] Open redirect via the Turnstile page|$100|23-11-2026|


**Prashanth Pambala**

- Email: `***kee@proton.me`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Search] RXSS in search functionality |$50|01-07-2025|


**Kunal Gavade**

- Email: `***kee@proton.me`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Feedback] XSS in create post feature |$120|28-11-2025|


**Seth Akuoko Henneh**

- Email: `***007@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Unauthorized resource access in Rewrite API |$50|19-11-2025|
|LOW|[Kagi Search] CSRF in billing credits |$70|04-12-2025|
|LOW|[Kagi News] Outdated nginx server|$50|18-02-2026|

**Ola**
- Email: `***897@icloud.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] RXSS in forgot password endpoint |$70|04-12-2025|

**Erick Fernando Xavier de Oliveira**

- Email: `***dox@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Search] CSRF bypass via RXSS in Smallweb API|$120|05-03-2026|

**Abdelillah**

- Email: `***oui@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Translate] DOM-based XSS |$120|27-04-2026|


**Frozzipies**

- Email: `***ies@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Orion Browser] HTTP authentication prompt spoofing|$200|08-06-2025|
|MODERATE|[Orion Browser] Browser crash via a malicious extension manifest|$200|16-06-2025|


**Norwin Boniao**

- Email: `***iao@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Summarizer] Stored XSS in video titles|$200|27-06-2025|
|MODERATE|[Orion Browser] Stored XSS in Kagi Search results|$200|16-07-2025|


**Nandhu**

- Email: `***178@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Assistant] File upload size restriction bypass|$200|01-07-2025|


**Pavan Baile**

- Email: `***e14@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Access to cached account data after logout|$50|28-07-2025|


**Saad Sayed**

- Email: `***360@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Insufficient rate limiting on signup|$100|28-07-2025|


**Albert Pedersen**

- Email: `***ert@albertpedersen.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Search] SSRF in the image proxy|$200|05-08-2025|


**Sogai Mohamedamine**

- Email: `***ine@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Stored HTML injection in lens creation|$50|05-08-2025|


**bountyware**

- Email: `***are@proton.me`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Information disclosure via Prometheus metrics|$50|08-08-2025|
|LOW|[Orion Browser] Information disclosure on browser.kagi.com|$50|21-03-2026|


**Imran Shaikh**

- Email: `***704@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Open redirect in notification acknowledgement|$50|25-11-2025|


**Roman Kartshikyan**

- Email: `***yan@vektor-x.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] CSRF allows API key deletion|$70|28-11-2025|


**Manav D**

- Email: `***shi@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Maps] Reflected XSS in the infobox endpoint|$80|31-12-2025|


**Rushikesh Kenjale**

- Email: `***481@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] Trial search quota bypass via a race condition|$100|16-03-2026|
|LOW|[Kagi Search] Missing rate limiting on sudo mode authentication|$50|17-03-2026|


**Adam Shostack**

- Email: `***dam@shostack.org`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] HTML injection in search results|$90|17-03-2026|


**Tanvir Imon**

- Email: `***.45@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi News] Blind SSRF in the favicon proxy|$70|12-04-2026|


**Bhagirath Saxena**

- Email: `***678@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Browser Extension] Session token persisted in dynamic request rules|$100|30-04-2026|


**Khalid Elbaghdadi**

- Email: `***0x1@gmail.com`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi FastGPT] Reflected XSS|$120|04-05-2026|


**Erkan van Leerdam**

- Email: `***dam@inbo.cx`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Assistant] Deleted threads reappear in the new interface|$90|22-06-2026|


**Lyra Rebane**

- Email: `***@lyra.horse`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|MODERATE|[Kagi Translate] Session hijacking|$150|27-07-2026|
|MODERATE|[Kagi Assistant] Stored XSS|$150|07-09-2026|
|MODERATE|[Kagi Translate] Kagi Search session hijacking via the browser extension|$400|08-11-2026|


**Pierre Rudloff**

- Email: `***act@rudloff.pro`
- Valid reports

| Severity | Report name | Rewarded | Date |
|:---------|:----------------|:-----------|:-----------|
|LOW|[Kagi Search] XSS in search result descriptions|$150|02-11-2026|
