# SOC-Alert-Investigation
Simulated SOC alert investigation with log analysis and incident response steps.
# SOC Alert Investigation

## Scenario
Multiple failed login attempts detected from a single IP address.

## Objective
Investigate the alert and determine if it indicates a brute force attack.

## Tools Used
- Splunk (Lab Environment)
- Windows Event Logs

## Investigation Steps
1. Filtered Event ID 4625 (Failed Login)
2. Identified source IP
3. Counted login attempts
4. Checked if login succeeded

## Findings
- 25 failed login attempts from 192.168.1.10
- No successful login detected
- Possible brute force attempt

## Response Action
- Blocked suspicious IP
- Escalated to L2 team

## Learning Outcome
Improved log analysis and incident response understanding.
