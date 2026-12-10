# Linux SSH Monitoring Investigation

## Objective

Monitor SSH activity received from Linux systems into Splunk Enterprise.

## Environment

- Windows Host: 192.168.1.111
- Ubuntu Server: soclab (192.168.1.131)
- Splunk Enterprise
- Splunk Universal Forwarder

## Validation

The host "soclab" was successfully observed within Splunk searches.

Connectivity to the receiving port (9997) was validated and data forwarding was confirmed.

## Detection

SSH authentication activity was monitored using Splunk searches.

## Findings

- SSH connectivity established
- Linux logs forwarded successfully
- Splunk receiving configured and operational

## Skills Demonstrated

- Linux Administration
- Splunk Universal Forwarder Deployment
- Log Collection
- Host Monitoring
- Security Operations
```

## Investigation

The Ubuntu server (soclab) generated multiple failed SSH authentication events. Log analysis identified repeated password failures from the same source IP address within a short period.

The activity was reviewed in Splunk by searching for failed password events and grouping them by source IP.

## Evidence

- Multiple failed SSH login attempts
- Same source IP observed repeatedly
- SSH service targeted
- Authentication failures recorded in Linux logs

## Impact Assessment

Repeated failed authentication attempts may indicate password guessing, password spraying, or brute-force activity against SSH services.

## Verdict

True Positive

## Recommended Actions

- Review source IP activity
- Monitor for successful authentications
- Consider implementing account lockout controls
- Restrict SSH access where possible

## Skills Demonstrated

- Linux Log Analysis
- Splunk Search Processing Language (SPL)
- Security Monitoring
- Alert Triage
- Incident Documentation
