# Troubleshooting Notes

This document records issues encountered while building the Wazuh FIM →
n8n → Telegram alert pipeline, along with the diagnostic approach used
in the lab.

## 1. Permission denied when appending to a protected file

### Symptom

A command similar to this fails:

``` bash
sudo echo "test message" >> /etc/wazuh-fim-test
```

### Cause

The shell performs `>>` redirection before or independently of the
elevated `echo` process. The redirection is therefore attempted with the
current user's permissions.

### Resolution

Use `sudo tee`:

``` bash
echo "test message $(date)" | sudo tee -a /etc/wazuh-fim-test
```

Verify the contents:

``` bash
sudo cat /etc/wazuh-fim-test
```

## 2. File creation alert not forwarded

### Symptom

Wazuh detects a newly created file, but no corresponding Telegram
notification arrives.

### Finding in the lab

The file-creation event was observed as:

  Rule ID   Description                  Level
  --------- -------------------------- -------
  554       File added to the system         5

The integration initially used:

``` xml
<level>7</level>
```

### Cause

The event's level was below the configured integration threshold.
Detection by Wazuh does not automatically mean that an alert qualifies
for every integration.

### Resolution

If the intention is to forward level-5 and higher alerts, change the
integration threshold to:

``` xml
<level>5</level>
```

Validate the XML, apply the configuration, restart the manager if
required by the deployment, and retest. Do not report the threshold
change as complete until both file-creation and file-modification alerts
are confirmed through n8n and Telegram.

## 3. HTTP 403: Basic authentication rejected

### Symptom

The webhook test returned:

``` text
HTTP STATUS: 403
RESPONSE: Authorization data is wrong!
WWW-Authenticate: Basic realm="Webhook"
```

### Finding in the lab

The n8n Webhook node was configured with **Header Auth**, while the
Wazuh integration request did not include the configured Header Auth
credential.

### Resolution used during connectivity troubleshooting

The Webhook node's authentication was changed to `None`, and the
end-to-end workflow subsequently delivered a Telegram notification.

### Security follow-up

An unauthenticated webhook should not be considered production-hardened.
Implement a shared-secret or authentication mechanism that the Wazuh
integration can send and n8n can validate. Confirm the behavior with an
end-to-end test before relying on it.

## 4. Cloudflare error 1010

### Symptom

A direct HTTP test returned a Cloudflare response with:

``` text
error code: 1010
```

### Diagnostic approach

-   Record the response status, body, and headers.
-   Review Cloudflare Security Events for the matching request and
    blocking feature.
-   Check whether the request reached the origin.
-   Distinguish Cloudflare-generated responses from n8n webhook
    responses.

Adding a descriptive User-Agent such as:

``` text
Wazuh-n8n-Integration/1.0
```

can identify the client, but it is not an authentication method and does
not guarantee that Cloudflare will allow the request.

Do not disable Cloudflare security globally to resolve a single webhook
issue. If a security exception is necessary, scope it narrowly to the
intended hostname, webhook path, and verified blocking feature.

## 5. XML configuration validation

Before applying a Wazuh manager XML configuration, validate it:

``` bash
python3 -c "import xml.etree.ElementTree as ET; ET.parse('config/wazuh_cluster/wazuh_manager.conf'); print('XML VALID')"
```

If validation fails:

1.  Read the parser error and line number.
2.  Check for duplicate root elements or malformed tags.
3.  Confirm that the integration block is inside the correct
    configuration root.
4.  Validate again before restarting the manager.

Use the actual configuration path for your deployment.

## 6. Integration log review

For the lab's Docker container name, inspect custom integration messages
with:

``` bash
docker exec single-node-wazuh.manager-1 sh -c \
'grep -i "custom-n8n" /var/ossec/logs/ossec.log | tail -20'
```

Review recent integration errors:

``` bash
docker exec single-node-wazuh.manager-1 sh -c \
'grep -iE "integration|webhook|error|failed" /var/ossec/logs/ossec.log | tail -30'
```

Container names and log paths may differ in other deployments.

## 7. n8n execution not visible

If Wazuh appears to send an alert but no n8n execution is visible,
check:

-   The workflow is published or active as required by the n8n version.
-   Wazuh is using the Production URL, not the Test URL.
-   The HTTP method is `POST`.
-   The webhook path matches the configured path.
-   Authentication settings match what the sender supplies.
-   Cloudflare and reverse-proxy logs show whether the request reached
    n8n.
-   The Wazuh integration log contains a delivery error.

## 8. Telegram notification not received

If n8n receives the webhook but Telegram does not receive a message,
isolate the problem within the n8n workflow:

1.  Open the relevant n8n execution.
2.  Identify the first failed node.
3.  Inspect the node's error output.
4.  Confirm the Telegram credential is configured in n8n.
5.  Confirm the destination chat or group is correct.
6.  Check that the workflow maps the expected fields from the incoming
    Wazuh JSON.

Never publish Telegram bot tokens or chat identifiers in public
troubleshooting screenshots.

## 9. General troubleshooting sequence

Use this order to isolate failures:

1.  **Endpoint:** Did the monitored file operation occur?
2.  **Wazuh Agent:** Did the agent report the event?
3.  **Wazuh Manager:** Was an alert generated, and what were its rule ID
    and level?
4.  **Integration filter:** Did the alert meet the configured threshold?
5.  **Custom integration:** Did the script execute and attempt delivery?
6.  **Network/security layer:** Did Cloudflare or the reverse proxy
    block the request?
7.  **n8n:** Did the webhook receive and process the payload?
8.  **Telegram:** Did the notification node deliver the message?

This layered approach avoids changing multiple components at once and
helps identify the actual failure point.
