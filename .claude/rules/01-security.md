# Rule: Security

**Priority:** CRITICAL - Always enforced, no exceptions.

## Purpose

Prevent security vulnerabilities from entering the codebase. Security issues are blocking - code with security violations must not be committed.

---

## Rules

### 1. No Hardcoded Secrets

**NEVER** commit:
- API keys, tokens, passwords
- Private keys, certificates
- Database credentials
- AWS/GCP/Azure credentials
- JWT secrets
- Encryption keys

```typescript
// BAD - Hardcoded secret
const API_KEY = "sk-1234567890abcdef";
const dbPassword = "mysecretpassword";

// GOOD - Environment variable
const API_KEY = process.env.API_KEY;
const dbPassword = process.env.DB_PASSWORD;
```

**Detection:** Before committing, scan for patterns:
```bash
grep -rn --include="*.ts" --include="*.js" --include="*.php" \
  -E "(password|secret|api_key|token)\s*[:=]\s*['\"][a-zA-Z0-9]" .
```

### 2. Input Validation

**ALL** user input must be validated before use:

```typescript
// BAD - No validation
app.post('/user', (req, res) => {
  db.query(`SELECT * FROM users WHERE id = ${req.body.id}`);
});

// GOOD - Parameterized query + validation
app.post('/user', (req, res) => {
  const id = parseInt(req.body.id, 10);
  if (isNaN(id) || id < 0) {
    return res.status(400).json({ error: 'Invalid ID' });
  }
  db.query('SELECT * FROM users WHERE id = $1', [id]);
});
```

### 3. Secure Cryptography

Use modern, secure algorithms:

| Use | Don't Use |
|-----|-----------|
| bcrypt, Argon2 | MD5, SHA1 for passwords |
| AES-256-GCM | DES, 3DES, ECB mode |
| RSA-2048+ or Ed25519 | RSA-1024 |
| TLS 1.3 | SSL, TLS 1.0/1.1 |

```typescript
// BAD - Weak hashing
const hash = crypto.createHash('md5').update(password).digest('hex');

// GOOD - Secure hashing
const hash = await bcrypt.hash(password, 12);
```

### 4. SQL Injection Prevention

**ALWAYS** use parameterized queries:

```typescript
// BAD - SQL injection vulnerable
const query = `SELECT * FROM users WHERE email = '${email}'`;

// GOOD - Parameterized
const query = 'SELECT * FROM users WHERE email = $1';
const result = await db.query(query, [email]);
```

### 5. XSS Prevention

**ALWAYS** escape output in HTML contexts:

```typescript
// BAD - XSS vulnerable
element.innerHTML = userInput;

// GOOD - Text content (auto-escaped)
element.textContent = userInput;

// GOOD - Sanitized HTML
element.innerHTML = DOMPurify.sanitize(userInput);
```

### 6. Authentication & Authorization

- Use established libraries (Passport, NextAuth, Laravel Sanctum)
- Implement proper session management
- Use CSRF tokens for state-changing operations
- Apply principle of least privilege

### 7. Dependency Security

Before adding dependencies:
```bash
npm audit
# or
composer audit
```

Don't add packages with known critical vulnerabilities.

---

## Enforcement

| Violation | Action |
|-----------|--------|
| Hardcoded secret | BLOCK commit, remove immediately |
| SQL injection | BLOCK commit, fix required |
| XSS vulnerability | BLOCK commit, fix required |
| Weak crypto | BLOCK commit, upgrade required |
| Missing input validation | WARNING, fix before merge |

---

## Exceptions

None. Security rules have no exceptions.

If a security rule appears to conflict with requirements, escalate to security review - do not bypass.
