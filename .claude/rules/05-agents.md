# Rule: Agents

**Priority:** MEDIUM - Guidance for effective agent delegation.

## Purpose

Use specialized agents effectively to maximize productivity. Know when to delegate and when to handle tasks directly.

---

## Rules

### 1. Agent Selection

Choose the right agent for the task:

| Task Type | Agent | Command |
|-----------|-------|---------|
| **Security audit** | Security Auditor | `/security` |
| **Architecture review** | System Architect | `/architect` |
| **Code review** | Skeptical Reviewer | `/review` |
| **Critical feedback** | Ruthless Mentor | `/mentor` |
| **Sprint planning** | Sprint Prioritizer | `/plan` |
| **UX/Accessibility** | UX Architect | `/ux` |
| **DevOps/CI-CD** | DevOps Automator | `/devops` |
| **Testing strategy** | Test Analyzer | `/test-analyze` |
| **Documentation** | Documentation Agent | `/docs` |

### 2. When to Use Agents

**USE an agent when:**
- Task requires specialized expertise
- You need a second opinion
- Task is complex (multi-step, cross-cutting)
- Quality gates are required
- Critical systems are involved

**DON'T use an agent when:**
- Task is trivial (< 5 minutes)
- You already know the exact solution
- Context switching would slow you down
- Simple CRUD operations

```
# GOOD - Complex task, use agent
/security Review the authentication flow for vulnerabilities

# BAD - Trivial task, just do it
/security Add console.log for debugging
```

### 3. Agent Chaining

For complex tasks, chain agents:

```
1. /brainstorm [feature]     → Clarify requirements
2. /plan [feature]           → Break into tasks
3. /architect [design]       → Validate architecture
4. [implement]               → Write the code
5. /test                     → Run tests
6. /security                 → Security audit
7. /review                   → Code review
8. /mentor                   → Final critique
```

### 4. Autonomous Mode

Use `/autonomous` for:
- Full issues/epics
- When quality gates are mandatory
- Unattended development

```bash
# Interactive - for single issues
/autonomous --issue 123

# Epic - for multiple related issues
/autonomous --epic 100

# With quality target
/autonomous --issue 123 --target 95
```

**Exit conditions:**
- Score ≥ 95: Success, creates PR
- Score 85-94 after 10 iterations: Creates PR with "needs-review" label
- Score < 85 after max iterations: BLOCKED, human intervention required

### 5. Agent Input Quality

Provide clear, specific inputs:

```
# BAD - Vague
/security check this code

# GOOD - Specific
/security Review user authentication flow in src/auth/:
- Focus on OWASP Top 10
- Check session management
- Verify password hashing (should use bcrypt)
- Check for SQL injection in login query
```

### 6. Trust But Verify

Agents provide recommendations, not mandates:

```
1. Review agent output critically
2. Verify findings exist before acting
3. Question recommendations that seem off
4. Use /mentor for a second opinion on major decisions
```

### 7. Multi-Agent Pipelines

For comprehensive reviews, use orchestration:

```bash
/orchestrate Review feature-xyz with:
- /security (required, blocks on critical)
- /architect (required, blocks on high)
- /review (required)
- /mentor (optional, advisory)
- /ux (if frontend)
```

### 8. Agent Context

Keep agents focused:

```
# BAD - No context
/architect review this

# GOOD - Clear scope and context
/architect Review the operator onboarding flow:
- Current: Hardcoded adapters, requires platform restart
- Target: Zero-downtime dynamic loading
- Constraints: Must maintain GLI-19 compliance
- Files: src/operators/, src/gateway/
```

### 9. Agent Limitations

Be aware of:

| Agent | Limitation |
|-------|------------|
| `/security` | Can't find all vulnerabilities, supplement with tools |
| `/review` | Might miss domain-specific issues |
| `/mentor` | Can be harsh, filter for actionable feedback |
| `/autonomous` | Needs clear acceptance criteria |

### 10. Parallel Agents

Run independent agents in parallel:

```
# These can run simultaneously
/security [files]
/review [files]
/test [files]

# Then aggregate results
/orchestrate --epic 100 --parallel
```

---

## Agent Scoring

Quality gates use consistent scoring:

| Gate | Max Score | Passing |
|------|-----------|---------|
| `/test` | 25 | Tests pass, coverage ≥ 80% |
| `/security` | 25 | 0 critical, 0 high vulnerabilities |
| `/review` | 20 | No critical smells, duplication < 5% |
| `/build` | 15 | Build succeeds |
| `/mentor` | 10 | No critical concerns |
| `/ux` | 5 | Accessibility, responsive, consistent |

**Total: 100 points, Target: 95+**

---

## Enforcement

| Violation | Action |
|-----------|--------|
| Skipping `/security` on auth code | WARNING |
| Skipping `/review` before merge | WARNING |
| No agents on critical changes | WARNING |
| Agent output ignored without justification | WARNING |

---

## Exceptions

- Hotfixes (document post-hoc)
- Trivial changes (typos, comments)
- Time-critical emergencies (document and remediate)

All exceptions require post-hoc documentation in PR.
