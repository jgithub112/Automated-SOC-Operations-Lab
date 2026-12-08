# Implementation Guide

## 1. Purpose

This document describes the implementation of the Automated SOC
Operations Lab using an Ubuntu endpoint, Wazuh, a custom Wazuh
integration, n8n, and Telegram.

The steps below describe the workflow established in the lab. Replace
example paths, container names, and hostnames with values from your own
deployment before reusing the instructions.

## 2. Prerequisites

-   An Ubuntu Linux endpoint with the Wazuh Agent installed and
    connected.
-   A running Wazuh Manager.
-   Docker access to the Wazuh Manager container, if deployed with
    Docker.
-   An n8n instance reachable by the Wazuh Manager.
-   An n8n workflow with a Webhook node and Telegram notification step.
-   A Telegram bot and configured destination.
-   Administrative access to the systems being configured.

## 3. Configure the n8n webhook

Create or open the workflow that receives Wazuh alerts.

Configure the Webhook node with:

  Setting          Lab value
  ---------------- ----------------------------------------------------
  HTTP Method      `POST`
  Path             `wazuh-fim-alert`
  Authentication   `None` during initial connectivity troubleshooting
  Response         Immediately

The production webhook URL follows this pattern:

``` text
https://YOUR-N8N-DOMAIN/webhook/wazuh-fim-alert
```

Publish or activate the workflow as required by your n8n version, and
use the **Production URL** for Wazuh integration.

**Security note:** The lab temporarily used no webhook authentication to
isolate an HTTP 403 authentication problem. Do not treat an
unauthenticated public webhook as production-hardened. Before production
use, implement a shared-secret or authentication design supported by
both the Wazuh integration and n8n, and validate it end to end.

## 4. Configure the Wazuh integration

The lab uses a custom integration named `custom-n8n`.

Example manager configuration:

``` xml
<integration>
  <name>custom-n8n</name>
  <hook_url>https://YOUR-N8N-DOMAIN/webhook/wazuh-fim-alert</hook_url>
  <level>7</level>
  <alert_format>json</alert_format>
</integration>
```

The level shown above is the threshold used during the initial
successful end-to-end test. The project later identified a need to lower
the threshold to level 5 to include the file-creation event observed in
testing. Update this value only after confirming the desired filtering
behavior.

Use the configuration file and mount path applicable to your Wazuh
Docker deployment. Do not assume a host-side path is identical across
deployments.

## 5. Custom integration script

The custom integration script is responsible for accepting the alert
data and sending it to the configured webhook. The lab used a
descriptive User-Agent:

``` text
Wazuh-n8n-Integration/1.0
```

This header identifies the HTTP client; it is not an authentication
mechanism and does not bypass Cloudflare security controls.

Keep the actual script and configuration free of embedded secrets.
Publish only a sanitized example after reviewing the implementation and
permissions.

## 6. Validate and restart

Before restarting the manager, validate the XML file using the actual
host-side configuration path. For example:

``` bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('config/wazuh_cluster/wazuh_manager.conf'); print('XML VALID')"
```

If the file is valid, restart the relevant manager container using the
container name in your environment. In the lab, the container name used
in commands was:

``` text
single-node-wazuh.manager-1
```

Example:

``` bash
docker restart single-node-wazuh.manager-1
```

After restart, review the Wazuh manager log for integration
initialization and errors.

## 7. Generate FIM test events

On the monitored Ubuntu endpoint, create a test file:

``` bash
sudo touch /etc/wazuh-fim-test
```

Modify the file:

``` bash
echo "Wazuh FIM test $(date)" | sudo tee -a /etc/wazuh-fim-test
```

`sudo tee` is used because shell output redirection (`>>`) is performed
by the current shell, not by `sudo`. Piping into `sudo tee` gives the
file-writing operation elevated privileges.

Confirm the file contents:

``` bash
sudo cat /etc/wazuh-fim-test
```

## 8. Verify the end-to-end workflow

1.  Confirm Wazuh generated the expected FIM alert.
2.  Confirm the alert meets the configured integration severity
    threshold.
3.  Review Wazuh integration logs for delivery errors.
4.  Open n8n Executions and confirm the webhook received the request.
5.  Inspect the incoming JSON payload.
6.  Confirm the workflow processed the event.
7.  Confirm Telegram received the notification.

## 9. Deployment-specific values

Do not publish actual production values in this document. Record
deployment-specific values privately or use placeholders:

  Item                      Public documentation value
  ------------------------- --------------------------------
  n8n hostname              `YOUR-N8N-DOMAIN`
  Webhook path              `/webhook/wazuh-fim-alert`
  Wazuh manager container   `YOUR-WAZUH-MANAGER-CONTAINER`
  Telegram bot token        `[REDACTED]`
  Telegram chat ID          `[REDACTED]`
