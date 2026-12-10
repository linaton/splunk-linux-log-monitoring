# SSH Brute Force Investigation

## Alert Summary

A Splunk detection identified multiple failed SSH authentication attempts originating from the same source IP address.

## Detection Query

```spl
index=* "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count >= 5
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
