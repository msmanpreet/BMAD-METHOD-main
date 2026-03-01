# Compliance & Policy Review Checklist

## Pre-Review Setup
- [ ] Sprint/development cycle identified
- [ ] Scope of files to review confirmed
- [ ] All development stories complete
- [ ] All tests passing (100% pass rate)
- [ ] Code review completed (if required)
- [ ] PM and stakeholders identified

## Sexual Content Policy - Verification Checklist
- [ ] Scanned all source code files for sexual language
- [ ] Scanned all documentation files
- [ ] Scanned all test data and test files
- [ ] Scanned all configuration files
- [ ] Scanned all comments and documentation strings
- [ ] Scanned MockData and test fixtures
- [ ] Logged any findings with file path and line number
- [ ] Documented context for each violation
- [ ] Severity classification completed
- [ ] Remediation guidance provided

## Hardcoded Secrets Policy - Verification Checklist
- [ ] Scanned for hardcoded passwords (password=, pwd=, pass=, secret=)
- [ ] Scanned for API keys (apiKey=, api_key=, key=)
- [ ] Scanned for tokens (token=, access_token=, auth_token=, refresh_token=)
- [ ] Scanned for database credentials (user=, username=, password=, database_url=)
- [ ] Scanned for AWS credentials (AWS_SECRET_ACCESS_KEY, AWS_ACCESS_KEY_ID)
- [ ] Scanned for OAuth tokens
- [ ] Scanned for private keys and certificates
- [ ] Scanned for connection strings with embedded credentials
- [ ] Checked environment variable defaults (should not contain secrets)
- [ ] Reviewed all .env files (should be in .gitignore)
- [ ] Logged any findings with file path and line number
- [ ] Documented context for each violation
- [ ] Severity classification completed
- [ ] Remediation guidance provided (use env vars, vault, config management)

## Evidence Documentation
- [ ] File path recorded for each violation
- [ ] Line number documented
- [ ] Surrounding code context captured
- [ ] Severity level assigned (CRITICAL/HIGH/MEDIUM/LOW)
- [ ] Remediation recommendation provided
- [ ] Screenshot or copy of violation text saved

## Acceptance Document Generation
- [ ] Executive summary completed
- [ ] Development summary completed
- [ ] Policies reviewed section completed
- [ ] Detailed findings section completed
- [ ] Metrics and statistics calculated
- [ ] PM approval section prepared
- [ ] Document formatting verified
- [ ] Violations status updated (PENDING/FIXED)
- [ ] Document saved to: `{implementation_artifacts}/macquarieai.acceptance.doc`
- [ ] Backup copy archived

## PM Review Preparation
- [ ] PM notified of review completion
- [ ] macquarieai.acceptance.doc provided to PM
- [ ] Compliance status clearly communicated
- [ ] Violations (if any) explained with context
- [ ] Remediation guidance provided
- [ ] Timeline for any required fixes discussed

## Post-Review (If Violations Found)
- [ ] Developer assigned for remediation
- [ ] Developers fixed all violations
- [ ] Re-scan of fixed files completed
- [ ] Violation status updated to [FIXED]
- [ ] Acceptance document updated with remediation results
- [ ] PM approved remediated code
- [ ] Final approval documented

## Archival & Records
- [ ] Final macquarieai.acceptance.doc archived
- [ ] Review date recorded
- [ ] Reviewer (Guardian agent) documented
- [ ] Sprint identifier recorded
- [ ] Results added to compliance audit trail
- [ ] Stakeholders notified
- [ ] Project records updated

## Legend
- [ ] = Not completed
- [x] = Completed
- [*] = Completed with notes
