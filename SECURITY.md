# Security

## Reporting a vulnerability

If you believe you've found a security vulnerability in Pathway, please tell us before disclosing it publicly.

Email **support@pathway.build** with as much detail as you can: what you found, where you found it, and the steps to reproduce it. We treat every report seriously and will respond promptly.

## How Pathway protects your data and your cloud

**Credentials.** Cloud credentials are encrypted with AES-256-GCM before they're stored, and they never reach our AI models. You can delete stored credentials at any time.

**Organisations kept apart.** Every record is scoped to its organisation at the database layer, by design.

**Assessments only read.** They use read-only access on every cloud, and on Azure a separate Pathway Assessments application, so granting an assessment never grants the ability to change anything.

**Your cloud stays yours.** Everything Pathway builds is deployed into accounts you own, and Pathway never takes ownership of what it deploys. For builds, you can choose to review and approve each stage's plan before anything is applied.

**An audit trail.** Security-relevant events, such as sign-ins, permission grants and administrative actions, are recorded, and high-severity events are flagged for investigation.

The full policy is at [pathway.build/security](https://pathway.build/security).
