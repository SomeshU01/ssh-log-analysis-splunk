# Splunk Alert Configuration

## Alert Name:

Brute Force Detection Alert

## Condition:

More than 5 failed login attempts

## SPL:

index=ssh_logs event_type="Failed SSH Login"
| stats count by id.orig_h
| where count > 5

## Trigger:

* Per result

## Time Range:

* Last 10 minutes

## Action:

* Send Email Notification (optional)
