# Task 2: Analyze a Phishing Email Sample

**Cyber Security Internship, Elevate Labs**

## Objective
Identify phishing characteristics in a suspicious email sample.

## Tools Used
- Kali Linux terminal (`nano`, `grep`, `sha256sum`)
- Saved email file in text format (`phishing_sample.eml`)

## Sample Used
`phishing_sample.eml` is a short sample phishing email saved as a text file. It uses reserved example domains (`example.com`, `example.net`), so no real company, person or live website is involved. SHA-256 of the file is recorded below so the exact sample can be verified.

```
ff21115754ce35348d1c601e64e991d7914aef993eb48866ed3c5f50ade03e5f
```

## Method
1. Created a working folder `~/Task2_Phishing` and saved the email as `phishing_sample.eml`.
2. Extracted the `From`, `To` and `Subject` fields with `grep`.
3. Searched the body for urgent or threatening keywords with `grep -iE`.
4. Extracted every URL with `grep -Eo 'https?://[^ ]+'`.
5. Checked for attachments and for spelling or grammar errors by reading the full email.
6. Recorded a SHA-256 hash of the sample.

All commands and their output are in `analysis_commands.txt`. Screenshots are in `screenshots/`.



## Checks That Did Not Apply
- **Attachments:** none. The email carries no files.
- **Spelling and grammar:** no obvious errors. The text is clean, which shows that good grammar does not prove an email is safe.
- **Mismatched displayed link vs real link:** this is a plain-text email, so the link is shown exactly as written. There is no hidden HTML link to hover over.
- **Full header analysis (Received, SPF, DKIM, DMARC, Return-Path):** the sample contains only `From`, `To` and `Subject`. It has no routing headers, so an online header analyzer has nothing to check. On a real email I would copy the full raw headers into a free tool such as Google Admin Toolbox Messageheader or MXToolbox Email Header Analyzer and compare `From`, `Return-Path` and `Reply-To`, and look at the SPF, DKIM and DMARC results.

## Summary
The email is a phishing attempt. It combines an urgent and threatening subject, a generic greeting and sender, a vague claim of unusual activity, a deadline of "today", and a request to click an unencrypted link to verify identity. The sender domain also differs from the link domain. Together these are classic social engineering signs. The right action is not to click, report it, and delete it.

