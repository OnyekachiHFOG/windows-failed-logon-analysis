# Detecting Failed Logons in Windows

## Why I did this
I completed this project to gain practical experience in Windows security monitoring and understand how failed login attempts can reveal potential security threats. I wanted to learn how to use Windows Event Viewer to investigate authentication activities and identify suspicious login patterns.
## Setup
- Windows version 10.0.26300.10253
- Command Prompt (Administrator)
- Event Viewer, Security log

## What I did
1. Enabled auditing for successful and failed logons:

I used a Windows 10 environment, Command Prompt (Administrator), and Event Viewer to investigate failed login attempts.First, I enabled successful and failed logon auditing using the Windows auditpol command. I then entered an incorrect password three times to generate failed authentication events.

Next, I opened Event Viewer, accessed the Windows Security log, and filtered the records to identify Audit Failure events within the last hour. I focused on Event ID 4625, which records unsuccessful logon attempts.

I identified three failed logon events recorded on December 22, 2026, occurring approximately one minute apart. I also examined a successful logon event, Event ID 4624, and reviewed its details. Since its Subject was SYSTEM, I avoided incorrectly attributing that activity to my own sign-in.

   ```
   auditpol /set /subcategory:"Logon" /success:enable /failure:enable
   ```

   ![Logon auditing enabled](screenshots/1-enable-auditing.jpg)

2. Entered a wrong password three times.I used the command runas /user:YOUR_USERNAME cmd and then entered an incorrect password three times to generate failed authentication events.
3. Opened Event Viewer and filtered the Security log to Audit Failure events from the last hour.
4. Changed the filter to include Audit Success and looked at a 4624 event.

## What I found

Three failed logons (event ID 4625) on 2026-12-22, about one minute apart:

| Time | Event ID | Result |
|---|---|---|
| 10:23:39 AM | 4625 | Audit Failure |
| 10:24:38 AM | 4625 | Audit Failure |
| 10:25:44 AM | 4625 | Audit Failure |

![Failed logon events](screenshots/2-failed-logons-4625.jpg)

- **Logon type:** I also observed a successful logon event, which helped me understand the difference between failed and successful authentication records.

- **Failure reason:** My investigation confirmed that Windows records unsuccessful authentication attempts and provides useful information for further analysis, including timestamps, usernames, logon types, and failure reasons.

I also saw a successful logon (event ID 4624) at 10:31:00 AM. Its Subject was SYSTEM, so I am not treating it as my own sign-in.

![Successful logon event](screenshots/3-success-logon-4624.jpg)

## What was difficult
One challenge I encountered was distinguishing between relevant security events and other background system activities. I also needed to understand how to interpret different event IDs and their associated details.

## What I learned
This project helped me understand how security analysts use Windows Security logs to monitor authentication activities and investigate suspicious behaviour. I learned that repeated failed login attempts within a short period could indicate password guessing or a potential brute-force attack.

Most importantly, I gained hands-on experience with Windows auditing, Event Viewer, security event identification, and basic log analysis.
