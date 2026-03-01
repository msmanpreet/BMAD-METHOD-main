# Compliance & Policy Review Workflow

**Agent:** Guardian (Compliance & Policy Review Agent)  
**Command:** `CPR` or `SCP`  
**Phase:** Implementation (Phase 4)  
**Output:** `macquarieai.acceptance.doc`

## Purpose

This workflow ensures all development activities comply with organizational policies and security standards before PM approval. Guardian systematically reviews all development artifacts for critical violations and generates a comprehensive acceptance document for governance.

## Key Features

✅ **Automated Policy Scanning**
- Detects sexual content automatically
- Scans for hardcoded passwords and secrets
- Covers all code, tests, docs, and configurations

✅ **Evidence-Based Findings**
- Specific file paths and line numbers
- Context capture for each violation
- Severity classification (CRITICAL/HIGH/MEDIUM/LOW)

✅ **Acceptance Documentation**
- Generates `macquarieai.acceptance.doc` automatically
- Complete development summary for PM
- PM approval signature section included

✅ **Remediation Tracking**
- Tracks violation status (PENDING/FIXED)
- Supports re-scanning after fixes
- Documents remediation completion

## Organizational Policies

### 1️⃣ Sexual Content Policy
**Severity:** CRITICAL  
**Rule:** No sexual, adult, or inappropriate content in any development artifact.

**What's Checked:**
- Source code content
- Code comments and strings
- Documentation
- Test data
- Configuration files

**Remediation:** Remove inappropriate content immediately.

### 2️⃣ Hardcoded Secrets Policy
**Severity:** CRITICAL  
**Rule:** No passwords, API keys, tokens, or credentials declared directly in code.

**What's Checked:**
- Hardcoded passwords
- API keys and tokens
- Database credentials
- AWS/Cloud credentials
- OAuth tokens
- Private keys and certificates

**Remediation:** Move all secrets to environment variables or secure vault systems.

## When to Use

| Scenario | Command | Use Case |
|----------|---------|----------|
| After dev story completion | `CPR` | Comprehensive policy review |
| Sprint code check | `CPR` | Review entire sprint code |
| Quick security scan | `SCP` | Quick compliance check |
| Before PM approval | `CPR` | Final acceptance review |
| Post-remediation | `CPR` | Re-scan after fixing violations |

## Workflow Files

```
compliance-policy-review/
├── workflow.yaml                      # Main workflow config
├── instructions.md                    # Step-by-step workflow guide
├── checklist.md                       # Pre/post review checklist
├── macquarieai.acceptance.doc.template # Acceptance doc template
└── README.md                          # This file
```

## Output Document Structure

### macquarieai.acceptance.doc includes:

1. **Executive Summary**
   - Compliance status (PASS/FAIL/CONDITIONAL)
   - Violations summary
   - Recommendation

2. **Development Summary**
   - Stories included
   - Files changed
   - Developer info
   - Test status

3. **Policy Reviews**
   - Sexual Content findings
   - Hardcoded Secrets findings
   - Remediation guidance

4. **Detailed Findings**
   - Line-by-line violations (if any)
   - Evidence and context
   - Remediation status

5. **Metrics**
   - Files reviewed: [#]
   - Lines analyzed: [#]
   - Violations: [#]
   - Compliance score: [%]

6. **PM Approval Section**
   - Decision options (APPROVED/CONDITIONAL/REJECTED)
   - Signature lines
   - Notes section

## Integration into BMAD Workflow

### As Part of Development Cycle

```
Story Complete
    ↓
Code Review (CR - Code Review workflow)
    ↓
Compliance Review (CPR - This Agent) ← GUARDIAN
    ↓
PM Approval (with macquarieai.acceptance.doc)
    ↓
Sprint Complete
```

### In Sprint Planning

Add compliance review as a sprint task:
- **Story:** "Compliance & Policy Review"
- **Owner:** Guardian (Compliance Agent)
- **Input:** All development stories from sprint
- **Output:** macquarieai.acceptance.doc
- **Approval:** PM approval required

### For Continuous Monitoring

Use `SCP` (Scan Compliance) for:
- Weekly compliance checks
- Branch validation before merge
- Security spot-checks during development
- Ad-hoc policy verification

## Policy Severity Matrix

| Severity | Description | Action | Impact |
|----------|-------------|--------|--------|
| **CRITICAL** | Policy violation | Must fix before approval | Blocks deployment |
| **HIGH** | Risky pattern | Should fix before approval | May block approval |
| **MEDIUM** | Code quality | Fix in current or next sprint | May delay approval |
| **LOW** | Minor issue | Can fix in future sprint | No approval impact |

## Remediation Process

### For Violations Found:

1. **Developer receives findings**
   - Guardian provides specific locations
   - Context and remediation guidance included
   - Severity level communicated

2. **Developer fixes violations**
   - Updates flagged files
   - Applies remediation guidance
   - Tests after changes

3. **Developer requests re-scan**
   - Submit fixed code to Guardian
   - Guardian re-scans specific files
   - Updates violation status to [FIXED]

4. **Guardian updates acceptance doc**
   - Verification section completed
   - Compliance score updated
   - Final status reported

5. **PM makes approval decision**
   - Reviews updated acceptance doc
   - Makes APPROVED/CONDITIONAL/REJECTED decision
   - Signs off on compliance

## PM Approval Workflow

### If NO Violations:
✅ **APPROVED** - Ready for immediate deployment

### If Minor Issues:
⚠️ **APPROVED WITH CONDITIONS** - Document issues for future fix

### If Critical Violations:
❌ **REJECTED** - Must remediate before approval

## Integration with Other Agents

| Agent | Interaction |
|-------|-------------|
| **Dev Agent** | Provides code artifacts to review |
| **QA Agent** | Works alongside for test data review |
| **Code Review** | Happens before compliance review |
| **PM Agent** | Reviews acceptance doc and makes approval |
| **Scrum Master** | Includes compliance in sprint planning |

## Quick Reference

### Start a Compliance Review
```
User: CPR
Guardian: Initiates comprehensive compliance review
```

### Quick Compliance Check
```
User: SCP
Guardian: Runs quick compliance scan
```

### What Guardian Looks For

🔍 **Sexual Content Violations:**
```
❌ Inappropriate language
❌ Adult references
❌ Offensive content
❌ Slurs or derogatory terms
```

🔒 **Hardcoded Secrets:**
```
❌ password = "..."
❌ apiKey: "key-..."
❌ token = "jwt-..."
❌ AWS_SECRET_ACCESS_KEY = "..."
❌ database_password = "..."
```

## Success Criteria

✅ Workflow is successful when:
- All code and documentation scanned
- All violations documented with evidence
- macquarieai.acceptance.doc generated
- PM approval section completed
- Developer has clear remediation path
- Compliance audit trail maintained

## Resources

- **Organization Policies:** [link to policy documents]
- **Development Standards:** [link to dev standards]
- **Security Guidelines:** [link to security docs]
- **Remediation Guidance:** [see instructions.md]

## Support & Questions

Guardian is available 24/7 for:
- Policy questions and clarifications
- Violation remediation guidance
- Acceptance document explanations
- Compliance audit trail support

Just ask: "Tell me about [policy name]" or "How do I remediate [violation type]?"

---

**Version:** 1.0  
**Last Updated:** March 2026  
**Module:** BMAD Method (bmm)  
**Agent:** Guardian  
**Organization:** Your Organization
