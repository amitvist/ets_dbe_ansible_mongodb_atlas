# Ansible Role: send_email

## Overview

This role conditionally sends a notification email using the `community.general.mail` module. It supports customizable SMTP settings, TLS, attachments, and templated email bodies. If the send condition is not met, the role logs a debug message and skips sending.

## Requirements

- Ansible Collection: `community.general`
- A reachable SMTP server
- Optional: SMTP credentials if authentication is required
- A Jinja2 template for the email body located at:
  `roles/send_email/templates/send_email_body.j2`

## Role Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `send_email_send_condition` | ✅ | Boolean flag to control whether the email is sent |
| `send_email_smtp_host` | ✅ | SMTP server hostname |
| `send_email_smtp_port` | ✅ | SMTP server port (e.g., 25, 587, 465) |
| `send_email_smtp_username` | ❌ | SMTP username (if authentication is required) |
| `send_email_smtp_password` | ❌ | SMTP password (sensitive) |
| `send_email_to` | ✅ | Recipient email address(es) (string or list) |
| `send_email_cc` | ❌ | CC recipient(s) (string or list) |
| `send_email_from` | ✅ | Sender email address |
| `send_email_subject` | ✅ | Subject line of the email |
| `send_email_subtype` | ❌ | Email content subtype (`plain` or `html`) |
| `send_email_use_tls` | ❌ | Boolean to enable STARTTLS (`true` = secure: starttls) |
| `send_email_attachments` | ❌ | List of file paths to attach (default: `[]`) |

## Template

The email body is rendered from the Jinja2 template:
```
roles/send_email/templates/send_email_body.j2
```

## Security Notes

- Protect SMTP credentials using **Ansible Vault** or environment variables.
- Enable TLS (`send_email_use_tls: true`) when sending over untrusted networks.

## Execution Context

- The email is sent from the **control node** (`delegate_to: localhost`).

## Behavior

- If `send_email_send_condition` is `false`, the role logs a debug message and skips sending.
- If `true`, it sends the email using the provided configuration.

## Example Usage


- name: Send notification email
  roles:
    - role: send_email
      vars:
        send_email_send_condition: true
        send_email_smtp_host: "smtp.example.com"
        send_email_smtp_port: 587
        send_email_smtp_username: "user@example.com"
        send_email_smtp_password: "{{ vault_smtp_password }}"
        send_email_to: "recipient@example.com"
        send_email_from: "noreply@example.com"
        send_email_subject: "Deployment Notification"
        send_email_use_tls: true
        send_email_attachments:
          - "/tmp/deployment_log.txt"
