# IAM Access Review and Compliance Audit

## Overview

This hands-on, AI-assisted Identity and Access Management (IAM) project simulates a real-world access review and compliance audit using fictional employee and account records. It compares user access permissions against defined security policies to identify potential unauthorized access, incorrect group assignments, inactive accounts and missing information.

The project demonstrates practical IAM skills, least privilege, access governance and security compliance. It originated as an educational capstone.

## Objectives

- Review every supplied account against eight access policy rules.
- Identify enabled leavers, incorrect group memberships, potential duplicate accounts, inactivity and incomplete records.
- Record supporting evidence, policy references and recommended actions.
- Flag uncertainty for human verification rather than guessing.

## Methodology

The review uses employee records, user access records and an access policy. Two AI-assisted review runs were conducted using versioned prompts. The project owner defined the scope and quality requirements, reviewed outputs and refined the instructions. Original source files were to remain unchanged. No live IAM systems were accessed or modified.

## Reported Run 2 Results

| Metric | Count |
| --- | ---: |
| Employee records | 20 |
| Accounts reviewed | 23 |
| Individual policy checks | 184 |
| Accounts with findings | 11 |
| Audit findings | 12 |
| Compliant accounts | 12 |
| Non-compliant accounts | 3 |
| Accounts requiring verification | 8 |

Account counts and finding counts differ because one account can have multiple findings. Multiple accounts associated with one employee are not automatically unauthorized.

## Repository Structure

| Folder | Purpose |
| --- | --- |
| [01_Context](01_Context/) | Fictional source records and access policy |
| [02_Instructions](02_Instructions/) | Prompt V1 and Prompt V2 |
| [03_Agent_Outputs](03_Agent_Outputs/) | Excel reports for both review runs |
| [04_Review_and_Feedback](04_Review_and_Feedback/) | Retrospective review documentation |
| [05_Final_Report](05_Final_Report/) | Consolidated report |

## Recommended Actions

Confirm enabled leavers with HR, review incorrect access with application or access owners, and investigate unresolved records. Obtain appropriate approval before changing access. No remediation was performed in this simulation.

## Limitations

This is a simulated, file-based review, not a production audit or independently validated software engine. Matching summary counts across runs does not establish complete correctness. The retrospective review and final report require owner review. No external approval is claimed.

## Future Improvements

- Develop repeatable rule-level tests.
- Validate missing and inconsistent records.
- Compare automated findings with independently checked expected results.

## Licensing and Sharing

No open-source license is asserted. Confirm ownership, course sharing permissions and applicable third-party terms before publishing or licensing the materials.
