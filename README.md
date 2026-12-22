# Detecting Failed Logons in Windows

## Why I did this
[Write one or two sentences in your own words]

## Setup
- Windows version 10.0.26300.10253
- Command Prompt (Administrator)
- Event Viewer, Security log

## What I did
1. Enabled auditing for successful and failed logons:

   ```
   auditpol /set /subcategory:"Logon" /success:enable /failure:enable
   ```

   ![Logon auditing enabled](screenshots/1-enable-auditing.jpg)

2. Entered a wrong password three times. [Say how you did it, for example with runas or at the lock screen]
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

- **Logon type:** [Find this in the 4625 event details]
- **Failure reason:** [Find this in the 4625 event details]

I also saw a successful logon (event ID 4624) at 10:31:00 AM. Its Subject was SYSTEM, so I am not treating it as my own sign-in.

![Successful logon event](screenshots/3-success-logon-4624.jpg)

## What was difficult
[Anything that confused you, for example the many 5379 events]

## What I learned
[How could failed logon events help someone spot password guessing?]
