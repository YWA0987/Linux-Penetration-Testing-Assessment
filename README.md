# Linux Penetration Testing Assessment

**TryHackMe · Basic Pentesting** &nbsp; | &nbsp; Authorized training lab &nbsp; | &nbsp; December 20, 2026

I assessed one intentionally vulnerable Linux VM and documented six security findings. I rated the overall risk **High** because I confirmed access to two user accounts and found that one account could read another user's private key.

[Read the one-page security brief (PDF)](report/Linux-Security-Brief.pdf) · [Review the remediation plan](REMEDIATION.md)

## Findings

| ID | Severity | What I observed |
| --- | --- | --- |
| F-01 | **High** | A weak SSH credential allowed access to a regular user account. |
| F-02 | **High** | A user's private SSH key was readable by a different account. |
| F-03 | **High** | A backup exposed a plaintext credential to a signed-in user. |
| F-04 | Medium | A public web directory listed internal development notes. |
| F-05 | Medium | An SMB file share disclosed staff information to guests. |
| F-06 | Low | The SMB configuration showed signing as enabled and optional. |

## Why I prioritized account security

The first three findings affected who could sign in and who could read sensitive files. Changing a weak password alone would leave the exposed key and backup unaddressed. I recommended replacing exposed credentials, restricting access to key files and removing plaintext secrets from backups first.

The web and file-sharing issues exposed internal information. I rated optional SMB signing Low because the evidence showed a configuration gap. I did not demonstrate interception or relay.

## Scope and evidence

I used the TryHackMe AttackBox against the single assigned VM and recorded six open TCP services. The tools reported different SMB versions, so I made no version-specific claim. A framework mentioned in development notes also lacked independent confirmation.

TryHackMe accepted my final answer. The screenshot below preserves the masked result from my report.

![TryHackMe marks the submitted answer correct. The answer field is masked.](evidence/lab-result.png)

I did not demonstrate administrative access or persistence. I proposed [corrective actions and checks for each finding](REMEDIATION.md), but I did not apply or retest them.
