# Guardian Agent - Quick Start Guide

**Agent:** Guardian (Compliance & Policy Review Agent)  
**Version:** 1.0  
**Status:** ✅ Ready to Use  

---

## 🚀 Go Live in 2 Minutes

### Step 1: Test Guardian (Right Now!)

In your BMAD chat, type:

```
CPR
```

or

```
compliance-policy-review
```

**You should see:** Guardian introducing itself and asking what to scan.

### Step 2: Run Quick Compliance Check

```
SCP
```

**Result:** Guardian runs quick compliance scan on your current sprint code.

---

## 📋 What Guardian Does

### ✅ Scans For:

**1. Sexual Content**
- ❌ No inappropriate language
- ❌ No adult content
- ❌ No offensive language

**2. Hardcoded Secrets**
- ❌ No passwords in code
- ❌ No API keys visible
- ❌ No database credentials
- ❌ No AWS secrets

### 📄 Creates Document:

**macquarieai.acceptance.doc**
- Full development summary
- All policy violations found
- PM approval section
- Compliance score

---

## 🎯 Your 3-Step Process

### Before PM Approval

```
1. Dev Story Complete
   → Run: CPR (Compliance Policy Review)
   
2. Guardian Scans Code
   → Checks for violations
   → Documents findings
   
3. macquarieai.acceptance.doc Ready
   → Review with PM
   → PM approves or requests fixes
```

### If Violations Found

```
1. Developer Reads Findings
   → Gets specific line numbers
   → Reads remediation guidance
   
2. Developer Fixes Issues
   → Changes code/docs
   → Tests to verify working
   
3. Re-scan & Approve
   → Run: CPR again
   → Guardian confirms fixed
   → PM approves
```

---

## 🔥 Quick Reference

### Two Main Commands

**Full Review (Comprehensive):**
```
CPR
```
- Scans ALL code and docs
- Generates acceptance document
- For: End-of-sprint review, PM approval needed
- Time: 15-30 minutes
- Output: macquarieai.acceptance.doc

**Quick Check (Fast):**
```
SCP
```
- Scans current code
- Quick violation report
- For: During development, PR check
- Time: 2-5 minutes
- Output: Violation summary

---

## 📊 What Gets Scanned

**✓ Source Code**
- All .js, .ts, .py, .java, .go, etc.

**✓ Code Comments**
- All comments and strings

**✓ Configuration Files**
- All .yaml, .json, .env configs

**✓ Test Files**
- All test code and test data

**✓ Documentation**
- All .md and doc files

**✗ Not Scanned**
- node_modules/
- .git/
- build/ & dist/

---

## 🎁 Output You Get

### When No Issues Found
```
✅ COMPLIANCE RESULTS: NO VIOLATIONS FOUND
   Ready for immediate approval and deployment.
```

### When Issues Found
```
❌ VIOLATIONS FOUND (Critical)

Policy: Hardcoded Secrets
- File: config.js | Line: 45
- Issue: password="SecurePass123"
- Fix: Move to environment variable

Policy: Sexual Content
- File: utils.ts | Line: 120  
- Issue: [inappropriate content]
- Fix: Remove and replace
```

---

## 📝 macquarieai.acceptance.doc Contents

**Your PM will receive:**

| Section | Contains |
|---------|----------|
| Executive Summary | PASS/FAIL status, metrics |
| Development Summary | What was built, who built it |
| Policies Reviewed | Which policies checked |
| Findings | Violations with exact locations |
| Metrics | Files reviewed, compliance score |
| PM Approval | Signature section |

---

## 🛠️ Integration with Your Team

### For Developers
1. During dev: Run `SCP` to catch issues early
2. Before PR: Run `CPR` on your branch
3. Get feedback: Guardian tells you exactly what to fix
4. Fix and resubmit: Run `CPR` again to confirm

### For Code Reviewers
1. Code review happens first (CR workflow)
2. Then compliance review (Guardian)
3. Both complete before PM approval

### For PM
1. Receive: macquarieai.acceptance.doc
2. Review: Compliance findings
3. Decide: APPROVED / REQUEST FIXES / REJECTED
4. Sign: Acceptance document

### For Scrum Master
1. Add "Compliance Review" task to sprint
2. Track: CPR completion as sprint task
3. Report: Compliance metrics in sprint status

---

## 📌 Integration with BMAD Workflow

### Recommended Position

```
Story Complete
  ↓
Code Review (CR)
  ↓
★ Compliance Review (CPR) ← ADD THIS STEP
  ↓
PM Approval (with doc Guardian created)
  ↓
Done ✅
```

### Impact on Sprint Planning

**Add to sprint tasks:**
- Task: "Compliance & Policy Review"
- Owner: Guardian (Compliance Agent)
- Time: 1-2 hours per sprint
- Input: All dev stories
- Output: macquarieai.acceptance.doc

---

## ⚡ Pro Tips

### Catch Issues Early
- Run `SCP` daily during development
- Saves time fixing later
- Prevents surprises at end of sprint

### Keep History
- Archive macquarieai.acceptance.doc files
- Build compliance audit trail
- Shows continuous improvement

### Team Training
- Show team how CPR works once
- Use SCP as daily/weekly habit
- Include in dev standards

### Build Metrics
- Track violations trend
- Report compliance score
- Show improvement over time

---

## 🆘 Troubleshooting

### Guardian Not in Chat
```
Try: "Tell me about Guardian"
or: "Show me the compliance agent"
or: Search for "compliance" in agent list
```

### Can't Find Violations
```
Guardian might have already fixed them!
Check macquarieai.acceptance.doc for status.
```

### Need Help Understanding Violation
```
Ask Guardian: "Help me understand this violation"
Guardian will explain and give fix guidance.
```

---

## ✅ You're Ready!

Your Guardian Agent is:
- ✅ Installed and ready
- ✅ Configured for your org
- ✅ Integrated into workflow
- ✅ Available for use now

### Start Now:

In BMAD Chat, type:
```
CPR
```

Guardian will respond and guide you through the process!

---

## 📚 Learn More

- **Full Workflow Guide:** `instructions.md`
- **Integration Details:** `INTEGRATION-GUIDE.md`
- **Workflow Checklist:** `checklist.md`
- **Doc Template:** `macquarieai.acceptance.doc.template`

---

## 🎯 Your First Run

### Step 1: Open Chat
```
Type: CPR
Guardian responds with greeting
```

### Step 2: Specify Scope
```
Guardian asks: What should I review?
You answer: Sprint 1 code
Guardian: What files/stories?
```

### Step 3: Review Runs
```
Guardian scans all code/docs/tests
Guardian documents findings
Guardian generates acceptance doc
```

### Step 4: Document Ready
```
macquarieai.acceptance.doc created in:
{implementation_artifacts}/
Ready for PM review!
```

---

**Ready? Go! Type `CPR` in chat now! 🚀**

---

**Version:** 1.0  
**Created:** March 2026  
**Agent:** Guardian  
**Status:** ✅ Live & Ready
