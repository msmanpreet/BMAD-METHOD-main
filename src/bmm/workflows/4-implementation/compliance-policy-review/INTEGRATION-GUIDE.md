# Guardian Agent Integration Guide

**Last Updated:** March 2026  
**Module:** BMAD Method (bmm)  
**Agent Name:** Guardian  
**Agent Title:** Compliance & Policy Review Agent  

## Overview

This guide explains how to integrate the Guardian Agent (Compliance & Policy Review Agent) into your existing BMAD Method setup to enforce organizational policies throughout your development workflow.

## What You Get

✅ **Guardian Agent** - Compliance enforcement officer  
✅ **Compliance Review Workflow** - Systematic policy scanning  
✅ **Acceptance Document** - macquarieai.acceptance.doc for PM review  
✅ **Full Integration** - Part of your development process  

---

## Installation & Setup

### ✅ Step 1: Verify Files Are in Place

The Guardian Agent has been created in your BMAD installation:

**Agent Definition:**
```
src/bmm/agents/compliance-policy-review.agent.yaml
```

**Workflow Files:**
```
src/bmm/workflows/4-implementation/compliance-policy-review/
├── workflow.yaml
├── instructions.md
├── checklist.md
├── macquarieai.acceptance.doc.template
└── README.md
```

### ✅ Step 2: Verify Agent Configuration

The agent is already configured with:
- **Name:** Guardian
- **ID:** _macquarieai/bmm/agents/compliance-policy-review
- **Commands:** `CPR` (Compliance Policy Review) and `SCP` (Scan Compliance)
- **Module:** bmm (BMAD Method)

No additional configuration needed!

### ✅ Step 3: Update Agent Manifest (If Using Agent Registry)

If your setup uses an agent manifest, you may want to add Guardian:

**File:** `src/bmm/_config/agent-manifest.csv`

Add this row:
```
compliance-policy-review,Guardian,Compliance & Policy Review Agent,🛡️,bmm,"sexual-content-check, hardcoded-secrets-check, acceptance-documentation",active
```

### ✅ Step 4: Update Workflow Manifest (If Using Workflow Registry)

**File:** `src/bmm/_config/workflow-manifest.csv`

Add this row:
```
compliance-policy-review,Compliance & Policy Review,4-implementation,cpr;scp,"checks policies, generates acceptance doc, pm review",active
```

---

## Integrating into Your Development Process

### Option A: Standard Development Cycle (Recommended)

Add Guardian as part of your standard dev workflow:

```
Sprint Planning
    ↓
Story Creation (Create Story - CS)
    ↓
Development (Dev Story - DS)
    ↓
Code Review (Code Review - CR)
    ↓
★ COMPLIANCE REVIEW (CPR - Guardian Agent) ← NEW STEP
    ↓
PM Approval (with macquarieai.acceptance.doc)
    ↓
Deployment
    ↓
Sprint Completion
```

### Option B: Continuous Compliance Checking

Use Guardian for ongoing checks:

```
During Development:
- Developer creates branch
- Developer runs: SCP (Quick compliance check)
- Developer fixes any issues early
- Developer merges when compliance passed

Before PR Merge:
- Run: CPR on all code in PR

Post-Development:
- Full comprehensive: CPR on entire sprint
```

### Option C: Security-First Process

```
Story Creation → Development → Code Review → Security Scan (SCP) 
   → Remediation → Final Compliance (CPR) → PM Approval
```

---

## How to Use Guardian

### Command 1: CPR (Comprehensive Compliance Review)

Full policy review of all development artifacts.

```bash
User Input: CPR
or
User Input: compliance-policy-review
```

**What it does:**
1. Scans ALL code files
2. Scans ALL documentation
3. Scans ALL test files and test data
4. Checks for sexual content
5. Checks for hardcoded secrets
6. Documents ALL findings
7. Generates macquarieai.acceptance.doc
8. Prepares PM approval section

**When to use:**
- After development stories complete
- Before PM approval needed
- End of sprint compliance check
- Before deployment

**Output:** `{implementation_artifacts}/macquarieai.acceptance.doc`

---

### Command 2: SCP (Scan Compliance - Quick Check)

Quick compliance scan of current code.

```bash
User Input: SCP
or
User Input: scan-compliance
```

**What it does:**
1. Quick scan of source code
2. Scans for critical violations
3. Reports violations found
4. Gives quick remediation guidance
5. No formal acceptance document

**When to use:**
- During development (early catch)
- Before submitting PR
- Daily/weekly spot checks
- Branch validation

**Output:** Quick report with violations (if any)

---

## Integration with Sprint Planning

### Adding Compliance Review to Sprint

**In Sprint Planning (SP) workflow:**

When creating sprint tasks, add:

```yaml
story:
  id: COMPLIANCE-REVIEW-001
  title: Compliance & Policy Review
  priority: HIGH
  owner: Guardian (Compliance Agent)
  input_from: All Dev Stories in Sprint
  dependencies:
    - All dev stories must be COMPLETE
    - Code review must be COMPLETE
    - All tests must PASS
  acceptance_criteria:
    - All code scanned for violations
    - Sexual content: 0 violations
    - Hardcoded secrets: 0 violations
    - macquarieai.acceptance.doc generated
    - PM approval section completed
  output: macquarieai.acceptance.doc
  time_estimate: 1-2 hours
```

---

## Integration with Other Agents

### With Dev Agent (Amelia)

```
Dev Agent → Creates code
    ↓
[Code Review by CR workflow]
    ↓
Guardian → Reviews for policy compliance
    ↓
[DEV AGENT NO LONGER INVOLVED]
```

**Communication:** Guardian receives code artifacts from dev stories.

### With QA Agent (Quinn)

```
QA Agent → Creates tests and test data
    ↓
Guardian → Reviews test data for sexual content
    ↓
Guardian → Checks test configs for hardcoded secrets
```

**Coordination:** Guardian reviews QA-generated test data along with all other artifacts.

### With Code Review (CR) workflow

```
Dev Story Complete
    ↓
Code Review (CR) → Quality checks, architecture, patterns
    ↓
Guardian (CPR) → Policy compliance checks
    ↓
Both complete → Ready for PM Approval
```

**Sequence:** Code review happens first, Guardian review ensures policies.

### With PM Agent (John)

```
Guardian generates: macquarieai.acceptance.doc
    ↓
PM Agent receives: Acceptance document
    ↓
PM reviews: Compliance status and findings
    ↓
PM decides: APPROVED / CONDITIONAL / REJECTED
    ↓
PM signs: Acceptance document
```

**Handoff:** Guardian prepares document with all PM-needed info.

### With Scrum Master (Bob)

```
Scrum Master → Plans sprint tasks
    ↓
Includes → Compliance Review task in sprint
    ↓
Tracks → CPR task completion
    ↓
Reports → Compliance status in sprint metrics
```

---

## PM Workflow with Guardian

### What PM Receives

**macquarieai.acceptance.doc** containing:

1. **Executive Summary**
   - Compliance status (PASS/FAIL)
   - Violations count
   - Compliance score %

2. **Detailed Findings** (if violations exist)
   - Exact file and line numbers
   - Violation evidence and context
   - Severity level
   - Remediation guidance

3. **Metrics**
   - Files reviewed
   - Lines analyzed
   - Policy check completeness

4. **PM Decision Section**
   - Approval options
   - Signature line
   - Notes area

### PM Decision Making

**If NO Violations Found:**
```
✅ APPROVED
Click: "APPROVED - Ready for deployment"
Sign: signature line
Process: Move to deployment
```

**If Minor Issues Found:**
```
⚠️ CONDITIONAL APPROVAL
Review: Low-severity findings
Click: "APPROVED WITH NOTES"
Document: Notes about issues
Sign: signature line
Process: Deploy with noted items to fix later
```

**If Critical Violations Found:**
```
❌ REJECTED
Review: Critical findings
Click: "REJECTED - Remediation required"
Document: Send back to developers
Sign: conditional signature
Wait: For remediation and re-scan
```

---

## Developer Remediation Workflow

### When Violations Found

**Developer receives:** macquarieai.acceptance.doc with violations

**Step 1: Review Violations**
- Open macquarieai.acceptance.doc
- Read specific file paths and line numbers
- Understand violation context
- Review remediation guidance

**Step 2: Fix Violations**

**For Sexual Content Violations:**
- Locate flagged content
- Remove or replace with appropriate text
- Test code functionality still works
- Verify no broken references

**For Hardcoded Secrets Violations:**
- Locate hardcoded secret
- Move to environment variable
- Update code to read from env var
- Test with different secret values
- Ensure code works in all environments
- Add to .gitignore if using .env

**Step 3: Request Re-scan**
```
Developer: "Guardian, please re-scan these fixed files"
Guardian: Re-scans specific files
Guardian: Updates acceptance doc with [FIXED] status
Guardian: Confirms zero violations remaining
```

**Step 4: Approval**
```
Updated macquarieai.acceptance.doc with:
- All violations status = [FIXED]
- Zero violations remaining
→ Ready for PM approval
```

---

## Customizing Policies

### To Add More Policies

Edit: `src/bmm/agents/compliance-policy-review.agent.yaml`

Add to `policies` section:

```yaml
  - id: "custom-policy-id"
    name: "Your Policy Name"
    severity: "CRITICAL"
    description: "Description of what the policy checks"
    check: "How Guardian should check for this"
    remediation: "How to fix if violated"
```

### To Modify Existing Policies

Edit: `src/bmm/agents/compliance-policy-review.agent.yaml`

Update in `policies` section the specific policy you want to change.

### To Change Policy Severity

Edit workflow files and change severity level:
- CRITICAL (blocks approval)
- HIGH (should fix before approval)
- MEDIUM (should track)
- LOW (future improvement)

---

## Audit Trail & Compliance Records

### Where Documents Are Stored

**Primary Location:**
```
{implementation_artifacts}/macquarieai.acceptance.doc
```

**Archive Location (Recommended):**
```
{project_knowledge}/compliance-archive/
  ├── sprint-1-acceptance.doc
  ├── sprint-2-acceptance.doc
  └── sprints-archive.md
```

### Creating Archive Records

After PM approval:

1. Save acceptance doc with sprint ID:
   ```
   macquarieai-sprint-{sprint-number}-acceptance.doc
   ```

2. Store in compliance archive folder

3. Create index file for audit trail:
   ```
   compliance-audit-trail.md
   ```

### Sample Audit Trail Entry

```markdown
## Sprint 1 - Compliance Record
- **Date:** 2026-03-01
- **Document:** macquarieai-sprint-1-acceptance.doc
- **Status:** APPROVED
- **Violations:** 0
- **Reviewer:** PM Name
- **Archive:** compliance-archive/Sprint-1/
```

---

## Reporting & Metrics

### Sprint Compliance Metrics

Add to sprint status report:

```
### Compliance Status
- Policies Checked: 2
- Critical Violations: 0
- Files Reviewed: 145
- Lines Analyzed: 12,847
- Compliance Score: 100%
- Status: ✅ COMPLIANT
```

### Project Compliance Dashboard

Track over time:

| Sprint | Date | Violations | Critical | Score | Status |
|--------|------|-----------|----------|-------|--------|
| 1 | 2026-03-01 | 2 | 0 | 95% | 🟡 Fixed |
| 2 | 2026-03-15 | 0 | 0 | 100% | ✅ Pass |
| 3 | 2026-03-29 | 4 | 1 | 80% | 🔴 Remediate |

---

## Troubleshooting

### Guardian Not Appearing in Chat

**Problem:** Guardian agent doesn't appear in agent list

**Solution:**
1. Verify file exists: `src/bmm/agents/compliance-policy-review.agent.yaml`
2. Check YAML syntax (use online YAML validator)
3. Reload chat interface
4. Run: `macquarieai-bmm-compliance-policy-review`

### Wrong Violations Being Reported

**Problem:** False positives or missed violations

**Solution:**
1. Review the exact violation in findings
2. Check if it matches policy definition
3. Provide feedback to adjust policy patterns
4. Update policy definitions if needed

### Acceptance Document Not Generated

**Problem:** macquarieai.acceptance.doc not created

**Solution:**
1. Verify output folder exists: `{implementation_artifacts}`
2. Check file permissions
3. Run CPR with verbose logging
4. Check implementation_artifacts path in config

### Tests or Code Failing After Fixes

**Problem:** Code broken after implementing remediation

**Solution:**
1. For secrets: Ensure env var is properly set before running
2. For content: Verify no logic broke when removing content
3. Re-run full test suite
4. Contact Guardian for remediation verification

---

## Best Practices

### ✅ DO

- ✅ Run SCP (quick scan) during development
- ✅ Run CPR (full scan) before PM approval
- ✅ Fix violations immediately when found
- ✅ Include compliance in sprint planning
- ✅ Archive acceptance documents quarterly
- ✅ Review compliance metrics regularly
- ✅ Involve PM in approval process
- ✅ Maintain audit trail for governance

### ❌ DON'T

- ❌ Don't ignore critical violations
- ❌ Don't skip compliance review before approval
- ❌ Don't modify policy checks without approval
- ❌ Don't work around Guardian checks
- ❌ Don't delete acceptance documents
- ❌ Don't change violation severity arbitrarily
- ❌ Don't use workarounds for hardcoded secrets

---

## Support & Help

### Get Help from Guardian

In chat, ask Guardian:
- "What's the sexual content policy?"
- "How do I remediate hardcoded secrets?"
- "Show me the macquarieai.acceptance.doc template"
- "What policies are you checking?"
- "How do I pass compliance review?"

### Get Guardian's Status

```
User: "Tell me about Guardian"
Guardian: Shows current status, policies, commands
```

### Access Documentation

- **Quick Reference:** [Compliance-Policy-Review README.md](./README.md)
- **Full Instructions:** [Instructions.md](./instructions.md)
- **Checklist:** [Checklist.md](./checklist.md)
- **Template:** [macquarieai.acceptance.doc.template](./macquarieai.acceptance.doc.template)

---

## Next Steps

### 1. Immediate Setup (Today)
- [ ] Verify Guardian files are in place
- [ ] Test Guardian with: `CPR`
- [ ] Review macquarieai.acceptance.doc template
- [ ] Create compliance archive folder

### 2. Integration (This Week)
- [ ] Update sprint planning to include compliance task
- [ ] Train team on CPR and SCP commands
- [ ] Set up compliance metrics tracking
- [ ] Create compliance audit trail document

### 3. Ongoing (Per Sprint)
- [ ] Run SCP during development
- [ ] Run CPR before PM approval
- [ ] Archive acceptance documents
- [ ] Review compliance metrics
- [ ] Incident response if violations found

### 4. Customization (As Needed)
- [ ] Add organization-specific policies
- [ ] Adjust policy severity levels
- [ ] Create custom compliance templates
- [ ] Build compliance dashboard

---

## Quick Start Command Reference

| Command | Full Name | Use Case | Output |
|---------|-----------|----------|--------|
| `CPR` | Compliance Policy Review | Full dev scan | macquarieai.acceptance.doc |
| `SCP` | Scan Compliance | Quick check | Violation report |
| `Help Guardian` | Get Guardian help | Learn about Guardian | Help menu |
| `Show policies` | List policies | Review all policies | Policy list |

---

## Document Locations

```
Project Root/
├── src/bmm/
│   └── agents/
│       └── compliance-policy-review.agent.yaml ← Agent Definition
└── src/bmm/workflows/
    └── 4-implementation/
        └── compliance-policy-review/ ← Workflow & Docs
            ├── workflow.yaml
            ├── instructions.md
            ├── checklist.md
            ├── README.md ← You are here
            └── macquarieai.acceptance.doc.template

{implementation_artifacts}/
└── macquarieai.acceptance.doc ← Generated acceptance docs
```

---

**Next: Read the [README.md](./README.md) for Guardian feature overview, or [instructions.md](./instructions.md) for step-by-step workflow guide.**

---

**Version:** 1.0  
**Last Updated:** March 2026  
**Created By:** macquarieai Guardian Integration  
**Organization:** Your Organization
