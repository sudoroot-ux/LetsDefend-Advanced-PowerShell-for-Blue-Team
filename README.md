> [!NOTE]
> **Legacy source repository.** The maintained report now lives in the consolidated [LetsDefend portfolio — Advanced PowerShell for Blue Team](https://github.com/sudoroot-ux/LetsDefend/tree/main/labs/automation-and-scripting/advanced-powershell-for-blue-team). Original files and Git history are retained here for provenance.

# Advanced PowerShell for Blue Team

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/security-automation/advanced-powershell). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Windows defensive automation. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Advanced_PowerShell_for_Blue_Team_Writeup-1.pdf)

## Executive summary

The report examines SecureString, SMTP credential construction, event queries, threat intelligence parsing, update auditing and cross-platform path handling.

## Scope and evidence

- Evidence source: Read-only PowerShell source inspection and quiz screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Trace credentials and data flow; identify event log and service cmdlets; inspect error handling; distinguish static findings from runtime validation.

## Defensive interpretation

Prefer supported secret storage and structured logs; test thresholds and alert delivery in an isolated environment before deployment.

## Limitations and confidence

No script execution, email delivery, API calls or actual incident findings claimed; final grading unavailable.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
