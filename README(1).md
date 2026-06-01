# Task 2 – Phishing Email Analysis

## Objective

The objective of this task is to analyze a phishing email sample and identify characteristics commonly used by attackers to deceive recipients. This exercise helps develop email threat analysis skills and awareness of phishing tactics.

---

## Tools Used

* Email client or saved email sample (HTML/text format)
* Free online email header analyzer
* Web browser

---

## Task Description

A phishing email sample was examined to identify indicators of compromise and social engineering techniques. The analysis focused on the sender information, email content, links, and overall legitimacy of the message.

---

## Methodology

### 1. Obtained a Sample Phishing Email

Two sample phishing emails impersonating cloud service providers (AWS and Microsoft Azure) were used for analysis.

### 2. Examined Sender Information

Reviewed the sender's email address to identify:

* Domain spoofing
* Suspicious sender names
* Mismatched display names and email addresses

### 3. Analyzed Email Headers

Used an online header analysis tool to inspect:

* Return-Path
* SPF records
* DKIM signatures
* Email routing information
* Sender authentication failures

### 4. Investigated Links and Attachments

Checked all hyperlinks and attachments for:

* Suspicious destinations
* Credential harvesting attempts
* Mismatched URLs

### 5. Reviewed Email Content

Looked for social engineering indicators such as:

* Urgency
* Fear tactics
* Reward-based incentives
* Requests for credentials

### 6. Checked Grammar and Formatting

Reviewed the email for:

* Spelling mistakes
* Grammar issues
* Unusual formatting
* Generic greetings

---

## Phishing Indicators Identified

### AWS Sample

* Promises a "$100 Amazon Gift Card" reward.
* Uses urgency: "Offer expires in 24 hours."
* Requests AWS account credentials.
* Includes a prominent call-to-action button.
* Uses a template variable (`{{.FirstName}}`) instead of a personalized name.
* Attempts to create trust by impersonating AWS.

### Azure Sample

* Offers an exclusive Azure discount.
* Creates urgency through limited-time language.
* Contains embedded links encouraging immediate action.
* Uses a template variable (`{{.FirstName}}`).
* Impersonates Microsoft Azure branding.
* Encourages users to click links without independent verification.

### Common Indicators

* Unexpected rewards or discounts.
* Urgent or time-sensitive language.
* Requests for account credentials.
* Brand impersonation.
* Suspicious links.
* Social engineering techniques.

---

## Findings

The analyzed emails exhibit multiple phishing characteristics designed to manipulate recipients into clicking malicious links and providing sensitive information. The combination of urgency, incentives, and trusted branding are common tactics used in phishing campaigns.

---

### What is phishing?

Phishing is a cyberattack that uses fraudulent emails, messages, or websites to trick users into revealing sensitive information such as passwords or financial details.

### How can you identify a phishing email?

* Check sender address carefully.
* Inspect links before clicking.
* Look for urgency or threats.
* Verify unexpected requests.
* Review grammar and formatting.

### What should you do if you receive a phishing email?

* Do not click links.
* Do not download attachments.
* Report the email.
* Delete it.
* Verify any requests through official channels.

---

## Outcome

Successfully identified phishing indicators in sample emails and gained practical experience in email threat analysis, phishing detection, and cybersecurity awareness.
