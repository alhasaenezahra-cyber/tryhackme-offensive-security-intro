# Security Finding | Broken Access Control

## Observation and scope

The guided TryHackMe exercise showed that a staff-only feature in a fictional banking application was insufficiently protected. The exercise illustrated why the application must verify the caller's permissions whenever a privileged function is requested.

## Potential impact

In a production application, an unauthorised change could undermine the accuracy of sensitive records and affect processes that rely on them. This impact is a risk assessment. The exercise involved fictional data and funds.

## Defensive recommendations

- Enforce authorisation on the server for every privileged action. Deny requests when the caller lacks the required permission.
- Apply least privilege so each role can perform only the actions needed for its duties.
- Log sensitive changes and denied privileged requests. Record who acted, which record was affected, the time and the outcome. Keep secrets out of logs.
- Monitor for unexpected privileged activity and review alerts against approved business activity.
- Test that each role can perform its approved actions and that disallowed requests leave records unchanged.

The [defensive diagram](../assets/authorisation-workflow.svg) depicts the proposed control. The lab did not validate these mitigations.
