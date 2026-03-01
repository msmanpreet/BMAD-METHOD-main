# Compliance & Policy Review Workflow Instructions

## Overview
This workflow ensures all development activities comply with organizational policies before PM acceptance. Guardian scans all development artifacts for critical violations and generates a comprehensive acceptance document.

## Workflow Steps

### Step 1: Scope Definition
- Identify the sprint or development cycle to review
- Confirm which code files, documentation, and test assets are in scope
- Verify all development stories are ready for compliance review
- Confirm PM and stakeholder names for acceptance documentation

### Step 2: Pre-Review Checklist
Before scanning begins:
- [ ] All development stories are marked complete with code merged
- [ ] All tests are passing (100% pass rate required)
- [ ] Code has passed initial code review (if available)
- [ ] Documentation is complete and current
- [ ] Test data and fixtures are finalized

### Step 3: Sexual Content Scan
Guardian will thoroughly scan all artifacts for:
- Sexual language or adult references in code
- Inappropriate comments or documentation
- Adult-oriented test data
- Offensive language or slurs

**Process:**
1. Scan ALL code files (source code, tests, configs)
2. Scan ALL documentation files
3. Scan ALL test data and fixtures
4. Document specific line numbers and context for ANY matches
5. Classify as VIOLATION if found

**Output:** Detailed findings report with file paths and line numbers

### Step 4: Hardcoded Secrets Scan
Guardian will thoroughly scan for:
- Password assignments (e.g., password="...", pwd=..., secret="...")
- API keys and tokens (e.g., apiKey=..., token=..., api_secret=...)
- Database credentials and connection strings
- AWS/cloud credentials
- Private keys and certificates
- OAuth tokens or refresh tokens

**Process:**
1. Scan ALL source code files for secret patterns
2. Search for common secret variable names and assignment patterns
3. Check environment variable usage (should NOT be hardcoded defaults)
4. Scan test fixtures and mock data
5. Document specific line numbers and context for ANY matches
6. Classify as VIOLATION if found

**Output:** Detailed findings with remediation guidance

### Step 5: Evidence Collection
For each violation found:
- Log file path and line number
- Capture context (surrounding code)
- Document severity (CRITICAL, HIGH, MEDIUM, LOW)
- Note remediation recommendation
- Take screenshot or copy exact violation text

### Step 6: Generate macquarieai.acceptance.doc

Create comprehensive acceptance document containing:

#### Section 1: Executive Summary
- Review scope (files reviewed, lines of code analyzed)
- Total violations found by policy
- Overall compliance status (PASS/FAIL/CONDITIONAL)
- Recommendation for PM

#### Section 2: Development Summary
- Sprint identifier
- Stories included in review
- Developer names
- Development start/end dates
- Files created/modified count
- Total lines of code added

#### Section 3: Policies Reviewed
- Sexual Content Policy: Status, findings count
- Hardcoded Secrets Policy: Status, findings count
- Additional organizational policies (if any)

#### Section 4: Detailed Findings

**If VIOLATIONS FOUND:**

**Policy: Sexual Content**
- Violation Count: [#]
- Severity: CRITICAL
- Findings:
  - File: [path] | Line: [#] | Issue: [context] | Status: [PENDING/FIXED]
  - [repeat for each violation]
- Remediation: Remove all inappropriate content immediately

**Policy: Hardcoded Secrets**
- Violation Count: [#]
- Severity: CRITICAL
- Findings:
  - File: [path] | Line: [#] | Type: [password/apikey/token] | Issue: [context] | Status: [PENDING/FIXED]
  - [repeat for each violation]
- Remediation: Migrate to environment variables or secure vault system

**If NO VIOLATIONS:**
- ✅ All policies compliant
- 0 violations found after comprehensive review

#### Section 5: Metrics & Statistics
- Total files reviewed: [#]
- Total lines of code reviewed: [#]
- Policies checked: [#]
- Total violations: [#]
- Critical violations: [#]
- High violations: [#]
- Remediation completion: [%]
- Compliance score: [%]

#### Section 6: PM Approval Section
```
COMPLIANCE REVIEW RESULTS

Project: [project name]
Review Date: [date]
Reviewed By: Guardian (Compliance Agent)
Sprint: [sprint]

Status: [ ] PASS - Ready for Approval
        [ ] CONDITIONAL PASS - Review required before approval
        [ ] FAIL - Critical violations must be resolved

Violations Found: [#]
Critical Issues: [#]
Blocking: [ ] Yes [ ] No

PM Signature: ______________________  Date: __________

PM Notes:
_________________________________________________
_________________________________________________
```

### Step 7: Violation Remediation (If Needed)

If violations are found:

1. **Developer Action:** Fix all violations according to remediation guidance
2. **Developer Updates:** Update violation status to [FIXED] in acceptance document
3. **Re-scan:** Guardian re-scans fixed files to confirm remediation
4. **Update Document:** Update macquarieai.acceptance.doc with remediation results
5. **Re-approval:** PM re-approves only after all violations remediated (if required)

### Step 8: Documentation & Archival

1. Save macquarieai.acceptance.doc to: `{implementation_artifacts}/macquarieai.acceptance.doc`
2. Archive with sprint records for compliance audit trail
3. Notify PM and stakeholders of review completion
4. Update sprint status with compliance review completion date

## Policy Severity Levels

**CRITICAL:** Prevents acceptance - must be resolved
- Sexual content in any form
- Hardcoded passwords, API keys, tokens

**HIGH:** Should be fixed before acceptance
- Weak security patterns
- Poor practices with potential impact

**MEDIUM:** Should be tracked for improvement
- Code quality items
- Documentation gaps

**LOW:** Can be addressed in future iterations
- Style inconsistencies
- Minor improvements

## Exit Criteria

Workflow is complete when:
- ✅ All development artifacts have been scanned
- ✅ All policy violations logged with evidence
- ✅ macquarieai.acceptance.doc fully populated
- ✅ PM approval section completed
- ✅ Document saved to implementation artifacts
- ✅ Stakeholders notified of review results

## Guardian's Decision Logic

- **PASS:** ✅ No critical violations found → Ready for PM acceptance
- **CONDITIONAL PASS:** ⚠️ Low-severity violations found → Review with PM, may conditionally approve
- **FAIL:** ❌ Critical violations found → Cannot approve, remediation required
