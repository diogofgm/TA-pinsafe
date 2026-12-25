---
layout: default
title: Configuration
nav_order: 5
---

# Configuration

## Configure Splunk

- Configure a new index (e.g. pinsafe) for the new logs
- Configure inputs

### Receiving syslogs on Splunk

{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, etc).

- Configure new UDP port (e.g. 514) pointing to the new index using the "pinsafe" sourcetype

```
[udp://<ip_address>:<port>]
connection_host = ip
index = pinsafe
sourcetype = pinsafe
disabled = 0

```


### Monitoring log files
- Configure a new file monitor input pointing to the new index using the "pinsafe" sourcetype

{: .note }
> For events with an RFC 3339 timestamp (e.g. from rsyslog) use the `pinsafe:rfc3339` sourcetype instead.

## PINsafe

- Configure syslog outputs

For more information please refer to the [PINsafe documentation](https://kb.swivelsecure.com/w/index.php/Splunk).
