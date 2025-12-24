# 🎯 POST-INSTALL INSTRUCTIONS FOR CLAUDE
**Version:** 1.4.0
**Last Updated:** 2025-12-23
**Package:** gl-life-claude-zen

**CRITICAL: Claude MUST follow these exact steps after package installation**

## ✅ Step-by-Step Setup (For Claude Code)

### Step 1: Verify Directory Structure
```bash
# Check that these directories exist:
ls -la
```

**Expected structure:**
```
./
├── .claude/          ✅ Framework configuration
├── Agent/            ✅ Your workspace (EDIT HERE)
├── scripts/          ✅ Your scripts (EDIT HERE)
├── test-site/        ✅ Integration testing site
├── node_modules/     ✅ Dependencies
├── package.json      ✅ Project config
└── README.md         ✅ Documentation
```

### Step 2: Create Initial Project Plan
```bash
# Option A: AI-assisted (Recommended)
npm run plan:generate "Your project description here"

# Option B: From requirements file
npm run plan:generate -- --from-file ./requirements.txt

# Option C: Interactive mode
npm run plan:generate
```

**After running plan:generate:**
- This creates `.claude/plans/plan-001-generated/PROJECT-REQUIREMENTS.txt`
- Claude should read this file and create `PROJECT-PLAN.json` in the same directory
- Follow the PLAN-SCHEMA.json structure exactly

### Step 3: Set Active Plan (If Multiple Plans Exist)
```bash
# Option A: Using command (recommended)
npm run plan:activate PLAN-001

# Option B: Manual file creation
echo PLAN-001 > .claude/ACTIVE-PLAN
```

**Note:** If you only have one plan, it's auto-activated. Skip this step.

### Step 4: Lock the Plan
```bash
npm run plan:init
```

**This creates:**
- `.claude/plans/<plan-id>/TASK-TRACKER.json` - Progress tracking
- `.claude/plans/<plan-id>/tasks/TASK-XXX.json` - Individual task files
- `.claude/plans/<plan-id>/.plan-locked` - Immutability marker

### Step 5: Start First Task
```bash
npm run task:next
```

**This will:**
- Find the first available task with no dependencies
- Mark it as "in_progress"
- Display task details and requirements

### Step 6: Work on the Task

**MANDATORY 9-STEP WORKFLOW:**
```
1. Read task file: .claude/plans/<plan-id>/tasks/TASK-XXX.json
2. Read related files mentioned in task
3. Make changes ONLY in ./Agent/ or ./scripts/
4. Write/update tests with real assertions
5. Run tests: npm test (must pass)
6. Commit: git commit -m "[TASK-XXX] Description"
7. Push: git push origin main
8. Verify ALL completion criteria met
9. Complete: npm run task:done TASK-XXX
```

## 🚨 HARD RULES (Enforced by Hooks)

1. **NO work without active task**
   - Hooks will BLOCK Edit/Write in Agent/ without active task

2. **Work ONLY on main branch**
   - NO feature branches
   - NO pull requests
   - Direct commits to main

3. **Edit ONLY in allowed directories**
   - ✅ ALLOWED: ./Agent/**
   - ✅ ALLOWED: ./scripts/**
   - ❌ BLOCKED: Everything else

4. **Tests MUST pass before commit**
   - Hooks validate npm test exit code
   - Fake/empty tests are BLOCKED

5. **UI components MUST have tests**
   - Component test files required
   - Must render, test props, events, API mocks

## 📋 Common Commands (Non-Interactive)

```bash
# Planning
npm run plan:generate "description"
npm run plan:generate -- --from-file ./requirements.txt
npm run plan:init

# Task Management
npm run task:start TASK-001
npm run task:next
npm run task:done TASK-001
npm run task:status

# Git Workflow
git add .
git commit -m "[TASK-XXX] Description"
git push origin main
```

## ⚠️  What NOT to Do

❌ Create feature branches
❌ Create pull requests
❌ Edit .md files (documentation)
❌ Edit .claude/ framework files
❌ Run scripts with node ./scripts/** (human executes)
❌ Run database CLI directly (psql, mysql, etc.)
❌ Force push (git push --force)
❌ Modify files outside ./Agent/ or ./scripts/

## 🎯 First Task Example

```bash
# 1. Generate plan
npm run plan:generate "Build a calculator with add/subtract functions"

# 2. Claude creates PROJECT-PLAN.json in .claude/plans/plan-001-generated/

# 3. Lock the plan
npm run plan:init

# 4. Start first task
npm run task:next
# Output: Starting TASK-001: Implement add function

# 5. Read task
cat .claude/plans/plan-001-generated/tasks/TASK-001.json

# 6. Write test
Write(./Agent/tests/calculator.test.js)

# 7. Write code
Write(./Agent/src/calculator.js)

# 8. Run tests
npm test

# 9. Commit
git commit -m "[TASK-001] Implement add function with tests"

# 10. Complete
npm run task:done TASK-001
```

## 📖 Additional Resources

- **Workflow details:** Read `.claude/ONBOARDING.md`
- **Permissions:** Read `.claude/settings.json`
- **Plan schema:** Read `.claude/PLAN-SCHEMA.json`
- **All commands:** Run `npm run help`

---

**This file is for Claude's reference. Human should read README.md instead.**
