# Testing and Validation

## 1. Purpose

This document records the functional tests performed on the Automated
SOC Operations Lab. It distinguishes observed results from planned
validation so that the repository does not claim unverified behavior.

## 2. Test environment

  Component             Test environment
  --------------------- -------------------------------------
  Endpoint              Ubuntu Linux
  Endpoint monitoring   Wazuh Agent
  SIEM/manager          Wazuh Manager
  Integration           `custom-n8n`
  Automation            n8n Webhook workflow
  Notification          Telegram Bot
  Test activity         File creation and file modification

## 3. Test cases and observed results

  -----------------------------------------------------------------------
  ID                Test              Expected behavior Observed result
  ----------------- ----------------- ----------------- -----------------
  FIM-01            Create a test     Wazuh detects a   Detected by Wazuh
                    file with `touch` new file          

  FIM-02            Append content    Wazuh detects an  Detected by Wazuh
                    using `sudo tee`  integrity change  

  INT-01            Forward a         Custom            Successful
                    qualifying Wazuh  integration sends end-to-end
                    JSON alert        the alert         forwarding
                                                        demonstrated

  N8N-01            Receive the       n8n records an    Successful
                    webhook request   execution and     
                                      receives JSON     

  TG-01             Deliver the       Telegram receives Successful
                    processed alert   a notification    
  -----------------------------------------------------------------------

## 4. Observed FIM rules

During testing, the following Wazuh rules were observed:

  Rule ID   Description                    Level Test activity
  --------- ---------------------------- ------- -------------------
  554       File added to the system           5 File creation
  550       Integrity checksum changed         7 File modification

The exact rule output should be retained as screenshot or sanitized JSON
evidence in the `screenshots/` and `sample-alerts/` directories.

## 5. Severity threshold validation

The initial integration configuration used:

``` xml
<level>7</level>
```

This meant that alerts below level 7 were not eligible for forwarding
through this integration.

Observed behavior:

-   Rule 554, level 5: detected by Wazuh, but below the initial
    forwarding threshold.
-   Rule 550, level 7: detected by Wazuh and eligible for forwarding.

A threshold of 5 was proposed to include both events. Mark this test as
**pending** until the configuration is updated, the manager is restarted
if required, and both creation and modification alerts are verified
through n8n and Telegram.

### Planned threshold retest

  -----------------------------------------------------------------------
  ID                Test              Expected result   Status
  ----------------- ----------------- ----------------- -----------------
  THR-01            Set integration   Configuration     Pending
                    threshold to 5    accepts the new   verification
                                      threshold         

  THR-02            Create a new      Level-5 alert is  Pending
                    monitored file    forwarded         verification

  THR-03            Modify the        Level-7 alert is  Pending
                    monitored file    forwarded         verification
  -----------------------------------------------------------------------

## 6. Webhook troubleshooting test

During initial connectivity testing, the webhook request returned HTTP
403. The response included:

``` text
Authorization data is wrong!
WWW-Authenticate: Basic realm="Webhook"
```

The n8n Webhook node was subsequently found to be configured for Header
Auth, while the Wazuh request did not provide the configured credential.
The webhook authentication setting was changed during troubleshooting,
after which the end-to-end workflow successfully delivered a
notification to Telegram.

The lab also observed a Cloudflare response with error code 1010 during
an earlier connectivity test. The available evidence does not establish
that this was the same cause as the later n8n Basic Auth rejection.
Treat these as observed troubleshooting responses rather than assuming a
single cause.

## 7. Evidence to include in the repository


  Evidence file                    What it demonstrates
  -------------------------------- -------------------------------------
  `01-wazuh-dashboard.png`         Wazuh manager/agent visibility
  `02-fim-file-creation.png`       Rule 554 file-creation detection
  `03-fim-file-modification.png`   Rule 550 integrity-change detection
  `04-n8n-workflow.png`            Webhook-to-notification workflow
  `05-n8n-execution.png`           Successful webhook execution
  `06-telegram-notification.png`   Delivered Telegram alert

Redact bot tokens, chat IDs, credentials, public or private IP addresses
where sensitive, internal hostnames, and webhook secrets before
publishing.

## 8. Overall result

The lab demonstrated an end-to-end path for a qualifying Wazuh FIM alert
to be forwarded to n8n and delivered through Telegram.

The initial successful test used an integration threshold of level 7 and
demonstrated forwarding of the level-7 integrity-change alert. Lowering
the threshold to level 5 and validating both event types remains a
separate verification task unless new test evidence is added.
