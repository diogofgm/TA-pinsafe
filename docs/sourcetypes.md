---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

## pinsafe* (all matching sourcetypes)

| Fields | Source |
| ------ | ------ |
| `dvc` | Calculated: `coalesce(dvc_name,dvc_ip,dvc_host)` |
| `dest` | Calculated: `coalesce(dest_name,dest_ip,dest_host,dest)` |
| `src` | Calculated: `coalesce(src_name,src_ip,src_host,src)` |
| `app` | Calculated: `lower(app)` |
| `vendor` | Calculated: `"Swivel Secure"` |
| `product` | Calculated: `"PINsafe"` |
| `vendor_product` | Calculated: `"Swivel Secure PINsafe"` |

## pinsafe:rfc3339

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `pinsafe:scheduler` | `PINsafe\[PINsafeScheduler` |
| `pinsafe:activemq` | `PINsafe\[ActiveMQ` |
| `pinsafe:session` | `PINsafe\[Session` |

```conf
TIME_PREFIX = ^
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%6N%Z
MAX_TIMESTAMP_LOOKAHEAD = 32
SHOULD_LINEMERGE = true
LINE_BREAKER = ([\n\r]+)\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}
```

## pinsafe

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `pinsafe:scheduler` | `PINsafe\[PINsafeScheduler` |
| `pinsafe:activemq` | `PINsafe\[ActiveMQ` |
| `pinsafe:session` | `PINsafe\[Session` |

```conf
TIME_PREFIX = ^
TIME_FORMAT = %b %d %H:%M:%S
MAX_TIMESTAMP_LOOKAHEAD = 15
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\n\r]+)\w{3} \d{2} \d{2}:\d{2}:\d{2}
```

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `pinsafe_basefields` |
| `src_ip`, `nas_id`, `agent`, `user`, `event_message` | Extraction `pinsafe_event` |
| `vendor_action`, `user` | Extraction `pinsafe_login` |
| `vendor_action`, `user` | Extraction `pinsafe_session_start` |
| `user`, `session_update` | Extraction `pinsafe_session_update` |
| `user` | Extraction `pinsafe_invalid_credentials` |
| `user`, `vendor_action`, `error_message` | Extraction `pinsafe_user_provision` |
| `dest_user`, `vendor_action`, `pinsafe_email_list` | Extraction `pinsafe_user_created` |
| `email` | Extraction `pinsafe_user_notifications` |
| `user`, `email` | Extraction `pinsafe_message_sent` |
| `user`, `channel` | Extraction `pinsafe_processing_user` |
| `user` | Extraction `pinsafe_other` |
| `error_message` | Extraction `pinsafe_error` |
| `vendor_action` | Extraction `pinsafe_action` |
| `user` | Extraction `pinsafe_user` |
| `src_ip`, `src_port`, `user`, `vendor_action` | Extraction `pinsafe_request` |
| `user` | Extraction `pinsafe_cn_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `pinsafe_actions` on `vendor_action` |
| `signature` | Lookup `pinsafe_signatures` on `vendor_signature` |

## pinsafe:scheduler

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `pinsafe_basefields` |
| `scheduler_event_message` | Extraction `pinsafe_scheduler_event_message` |
| `vendor_action`, `repository` | Extraction `pinsafe_scheduler_user_sync` |
| `vendor_action`, `repository` | Extraction `pinsafe_scheduler_processing` |
| `user` | Extraction `pinsafe_scheduler_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `pinsafe_actions` on `vendor_action` |
| `signature` | Lookup `pinsafe_signatures` on `vendor_signature` |

## pinsafe:activemq

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `pinsafe_basefields` |
| `user`, `email` | Extraction `pinsafe_message_sent` |
| `action` | Lookup `pinsafe_actions` on `vendor_action` |
| `signature` | Lookup `pinsafe_signatures` on `vendor_signature` |

## pinsafe:session

| Fields | Source |
| ------ | ------ |
| `dvc_ip`, `app`, `pid`, `log_level` | Extraction `pinsafe_basefields` |
| `len`, `src_ip`, `src_port`, `radius_event_message` | Extraction `pinsafe_radius_event` |
| `user`, `vendor_action`, `vendor_signature` | Extraction `pinsafe_radius_access_request` |
| `src_ip`, `nas_id`, `agent`, `user`, `event_message` | Extraction `pinsafe_event` |
| `user` | Extraction `pinsafe_session_event_message` |
| `user` | Extraction `pinsafe_session_ldap_context` |
| `user` | Extraction `pinsafe_session_user_locked` |
| `user` | Extraction `pinsafe_radius_cn_user` |
| `event_message` | Calculated: `coalesce(event_message,radius_event_message,scheduler_event_message)` |
| `action` | Lookup `pinsafe_actions` on `vendor_action` |
| `signature` | Lookup `pinsafe_signatures` on `vendor_signature` |

## Event types and tags

| Event type | Search | Tags |
| ---------- | ------ | ---- |
| `authentication_successfull` | `"Login successful for user"` | `authentication` |
| `authentication_unsuccessfull` | `"Login failed for user"` | `authentication` |
| `session_start` | `"Session started"` | `network`, `session`, `start` |
| `change` | `vendor_action=moved` | - |
| `change_configuration` | `"Configuration changes applied"` | - |
| `pinsafe_create_pin` | `"PIN created"` | `change`, `account` |
| `pinsafe_create_user` | `"User * created"` | `change`, `account` |
| `pinsafe_account_lock` | `"has been locked"` | `change`, `account` |
| `pinsafe_license_warning` | `"The number of users in the Sentry users group has exceeded the license"` | - |
| `pinsafe_start` | `"Session started for user"` | - |
| `pinsafe_end` | `"Login successful for user"` | - |
| `pinsafe_audit` | `Viewed the Sentry log.` | - |
| `pinsafe_radius` | `RADIUS` | - |
