# 05 — Local Account and Privileged Group Monitoring

## Objective

Investigate how Windows account and group changes appear in the SIEM, focusing on identity lifecycle and changes to administrative access.

## Methodology

I created a temporary local account named `SOC-LAB-IAM`, disabled it, added it to the local Administrators group, removed it from the group, and deleted it. The account was not used to sign in. The password was entered securely, and no credentials are included in this repository.

I verified the local account and group state, then located the corresponding security findings in Wazuh:

```
event.code: "4720" or event.code: "4732" or event.code: "4733" or event.code: "4726"
```

## Findings

| Event ID | Activity | Wazuh severity |
| --- | --- | --- |
| 4720 | User account created | Low |
| 4732 | Member added to a security-enabled local group | Medium |
| 4733 | Member removed from a security-enabled local group | Medium |
| 4726 | User account deleted | Medium |

Account disablement (4725) was verified locally and was not part of the four-event Wazuh query. The target account and group changes were verified during testing. The account was removed and the original administrator membership was restored.

## Supporting Evidence

![Four account lifecycle and group membership findings](../Screenshots/05-account-lifecycle.webp)

*The SIEM records account creation, privileged group addition and removal, and account deletion.*

## Security Interpretation

Unexpected local account creation or administrator group additions may indicate persistence or privilege escalation. Relevant ATT&CK concepts include [T1136.001 — Local Account](https://attack.mitre.org/techniques/T1136/001/) and [T1098 — Account Manipulation](https://attack.mitre.org/techniques/T1098/).

These events should be evaluated against approved administrative changes and the identity involved. In this lab, the actions were deliberately generated, the account remained disabled during the group-membership test, and no unauthorized access was demonstrated.
