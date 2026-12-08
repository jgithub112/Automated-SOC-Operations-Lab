# Architecture

## 1. Overview

The Automated SOC Operations Lab demonstrates an alert pipeline that
connects Linux endpoint file-integrity monitoring (FIM) to a SOC
notification channel.

The implemented components are:

-   **Ubuntu Linux endpoint:** the monitored host where file activity is
    generated for testing.
-   **Wazuh Agent:** collects endpoint events and reports them to the
    manager.
-   **Wazuh Manager:** evaluates events and generates security alerts
    using Wazuh rules.
-   **Custom Wazuh integration (`custom-n8n`):** forwards qualifying
    alerts as JSON to an n8n webhook.
-   **n8n:** receives and processes the webhook payload.
-   **Telegram Bot:** delivers the resulting notification to the
    configured Telegram destination.

## 2. Data flow

``` mermaid
flowchart TD
    A["Ubuntu Linux Endpoint"] --> B["Wazuh Agent"]
    B --> C["Wazuh Manager"]
    C --> D["FIM Detection and Alert Generation"]
    D --> E["Custom Integration: custom-n8n"]
    E --> F["HTTPS POST: JSON"]
    F --> G["n8n Webhook"]
    G --> H["Alert Processing"]
    H --> I["Telegram Bot"]
    I --> J["SOC Analyst"]
```

## 3. Component responsibilities

  Component         Responsibility
  ----------------- ---------------------------------------------------
  Ubuntu endpoint   Hosts files monitored during FIM tests
  Wazuh Agent       Collects endpoint telemetry
  Wazuh Manager     Analyzes events and generates alerts
  `custom-n8n`      Sends qualifying Wazuh alerts to the webhook
  n8n Webhook       Receives incoming HTTP POST requests
  n8n workflow      Extracts and formats alert information
  Telegram Bot      Sends notifications to the configured destination

## 4. Alert filtering

The Wazuh integration uses a minimum alert-level threshold. During the
initial successful end-to-end test, the configured threshold was level
**7**.

Two FIM rules observed during testing were:

  Rule ID   Description                    Level
  --------- ---------------------------- -------
  554       File added to the system           5
  550       Integrity checksum changed         7

With a threshold of 7, the level-7 modification alert qualified for
forwarding, while the level-5 file-creation alert did not.

A threshold change to level 5 was planned to include both event types.
The updated threshold should only be described as active after it has
been applied and verified.

## 5. Network communication

The custom integration sends an HTTPS POST request to the n8n production
webhook endpoint. The webhook path used in the lab is:

``` text
/webhook/wazuh-fim-alert
```

The public hostname and any credentials or secret values should be kept
out of public configuration examples. Use placeholders in this
repository.

## 6. Trust boundaries and security

The endpoint, Wazuh manager, public webhook endpoint, n8n workflow, and
Telegram service form separate trust boundaries.

Recommended safeguards:

-   Protect the webhook with an authentication or secret-validation
    mechanism supported by both the sender and receiver.
-   Restrict access to n8n and its workflow editor.
-   Keep bot tokens, webhook secrets, and credentials out of source
    control.
-   Use HTTPS for webhook delivery.
-   Avoid sending unnecessary sensitive endpoint data in Telegram
    messages.
-   Review Cloudflare and reverse-proxy security events when requests
    are blocked.

## 7. Scope and limitations

This project demonstrates FIM alert detection and automated
notification. It is not, by itself, a complete incident-response
platform. Automated containment, threat-intelligence enrichment, alert
correlation, and analyst case management are future enhancements unless
separately implemented and evidenced.
