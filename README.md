[README.md]

# Entra ID Identity Security Lab

A hands-on Microsoft Entra ID lab covering hybrid identity, lifecycle automation, Conditional Access, PIM, non-human and AI agent identities, access governance, and identity threat detection with KQL.

> Home lab built for learning. All users, groups and data are fictional. No credentials, tenant IDs or real organization data are stored in this repo.

![Lab architecture](docs/images/architecture.png)

<!-- Replace with your own diagram export. One sentence under it explaining the flow. -->

## What this lab demonstrates

| Skill area | Module | Key evidence |
| --- | --- | --- |
| Hybrid identity (AD to Entra ID) | [01](01-hybrid-identity/) | Cloud Sync config, provision-on-demand result |
| Identity lifecycle (joiner, mover, leaver) | [02](02-lifecycle-automation/) | `jml.ps1`, dynamic groups, Lifecycle Workflows |
| MFA, SSO, Conditional Access | [03](03-conditional-access/) | 7-policy baseline, SAML and OIDC apps |
| Privileged access (PIM) | [04](04-pim/) | Eligible roles, approval flow, audit history |
| Non-human identities | [05](05-non-human-identities/) | Certificate auth, managed identity, `nhi_inventory.ps1` |
| AI agent identity | [06](06-ai-agent-identity/) | Agent identity controls, written standard |
| Access governance | [07](07-governance/) | Access packages, SoD, access reviews |
| Detection and monitoring | [08](08-detections/) | 7 KQL detections, alerts, workbook |

## Environment

- Microsoft Entra ID tenant with Entra ID P2 and ID Governance trials
- Azure subscription (free account), all billable resources in one resource group
- On-prem AD: Windows Server DC (`lab.local`) from my [Windows AD lab](<!-- link to your other repo -->)
- Admin workstation: macOS with PowerShell 7, Microsoft Graph PowerShell SDK, Azure CLI

See [00-setup](00-setup/) for the full build and baseline decisions.

## What I learned

<!-- 3 to 5 bullets, in your own words. Lead with the hardest problem you solved. -->

- 
- 
- 

## Repo layout

```text
00-setup/                  tenant, trials, tools, baseline (break-glass, budget)
01-hybrid-identity/        AD to Entra with Cloud Sync
02-lifecycle-automation/   dynamic groups, JML script, Lifecycle Workflows
03-conditional-access/     auth methods, CA policies, SAML and OIDC SSO
04-pim/                    Entra roles, PIM for Groups, Azure resource roles
05-non-human-identities/   app registrations, managed identity, inventory
06-ai-agent-identity/      Entra Agent ID controls and written standard
07-governance/             entitlement management, SoD, access reviews
08-detections/             KQL detections, alert rules, workbook
docs/images/               architecture diagram and shared images
```

Each module folder has its own README (goal, what I built, evidence, problems and fixes, production notes) and a `screenshots/` folder.
