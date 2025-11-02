# Secret Detection Patterns

## Overview

Detects 12+ types of exposed secrets in code, configuration files, and documentation.

## Detection Patterns

### 1. API Keys & Tokens

**Patterns to Detect**:
```regex
# Generic API key pattern
[a-zA-Z0-9_-]*api[_-]?key[a-zA-Z0-9_-]*['"][\\s]*[:=][\\s]*['"][a-zA-Z0-9_-]{20,}['"]

# Stripe API keys
sk_(test|live)_[a-zA-Z0-9]{24,}
pk_(test|live)_[a-zA-Z0-9]{24,}

# SendGrid API keys
SG\.[a-zA-Z0-9_-]{22}\.[a-zA-Z0-9_-]{43}

# Twilio
SK[a-f0-9]{32}
AC[a-f0-9]{32}
```

**Examples**:
```typescript
// ❌ CRITICAL - Exposed API keys (these are fake examples!)
const stripeKey = 'STRIPE_SECRET_KEY_HERE';
const sendgridKey = 'SG.XXXXXXXXXXXXXXXXXXXX.XXXXXX';
const twilioSid = 'ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx';

// ✅ CORRECT - Environment variables
const stripeKey = process.env.STRIPE_SECRET_KEY;
const sendgridKey = process.env.SENDGRID_API_KEY;
const twilioSid = process.env.TWILIO_ACCOUNT_SID;
```

---

### 2. GitHub Tokens

**Patterns**:
```regex
# Personal Access Tokens (classic)
ghp_[a-zA-Z0-9]{36}

# Fine-grained Personal Access Tokens
github_pat_[a-zA-Z0-9_]{82}

# OAuth Access Tokens
gho_[a-zA-Z0-9]{36}

# User-to-server tokens
ghu_[a-zA-Z0-9]{36}

# Server-to-server tokens
ghs_[a-zA-Z0-9]{36}

# Refresh tokens
ghr_[a-zA-Z0-9]{76}
```

**Examples**:
```typescript
// ❌ CRITICAL
const githubToken = 'ghp_16C7e42F292c6912E7710c838347Ae178B4a';
const oauthToken = 'gho_16C7e42F292c6912E7710c838347Ae178B4a';

// ✅ CORRECT
const githubToken = process.env.GITHUB_TOKEN;
```

---

### 3. AWS Credentials

**Patterns**:
```regex
# AWS Access Key ID
(A3T[A-Z0-9]|AKIA|AGPA|AIDA|AROA|AIPA|ANPA|ANVA|ASIA)[A-Z0-9]{16}

# AWS Secret Access Key (base64, 40 chars)
[a-zA-Z0-9/+=]{40}

# AWS Session Token
[a-zA-Z0-9/+=]{200,}
```

**Examples**:
```typescript
// ❌ CRITICAL
const awsConfig = {
  accessKeyId: 'AKIAIOSFODNN7EXAMPLE',
  secretAccessKey: 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY'
};

// ✅ CORRECT
const awsConfig = {
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
};
```

---

### 4. Database Credentials

**Patterns**:
```regex
# Connection strings
(postgresql|postgres|mysql|mongodb)://[^\\s]+:[^\\s]+@[^\\s]+

# Database passwords in config
(db_password|database_password|pg_password)['"][\\s]*[:=][\\s]*['"][^'"]{8,}['"]

# Hardcoded credentials
(user|username|password|passwd|pwd)['"][\\s]*[:=][\\s]*['"][^'"]{3,}['"]
```

**Examples**:
```typescript
// ❌ CRITICAL - Exposed connection string
const dbUrl = 'postgresql://admin:MySecret123@db.example.com:5432/mydb';
const mongoUri = 'mongodb://user:password@cluster0.mongodb.net/db';

// ❌ CRITICAL - Hardcoded password
const dbConfig = {
  host: 'localhost',
  user: 'postgres',
  password: 'MySecretPassword123!',
  database: 'compileforge'
};

// ✅ CORRECT - Environment variables
const dbUrl = process.env.DATABASE_URL;
const dbConfig = {
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
};
```

---

### 5. Private Keys & Certificates

**Patterns**:
```regex
# RSA Private Keys
-----BEGIN (RSA )?PRIVATE KEY-----

# DSA Private Keys
-----BEGIN DSA PRIVATE KEY-----

# EC Private Keys
-----BEGIN EC PRIVATE KEY-----

# PGP Private Keys
-----BEGIN PGP PRIVATE KEY BLOCK-----

# OpenSSH Private Keys
-----BEGIN OPENSSH PRIVATE KEY-----
```

**Examples**:
```text
❌ CRITICAL - Private key in repository
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC...
-----END PRIVATE KEY-----

✅ CORRECT - Reference to secure storage
# Private keys stored in:
# - Production: AWS Secrets Manager
# - Development: Local .env (gitignored)
# - CI/CD: GitHub Secrets
```

---

### 6. JWT Tokens

**Patterns**:
```regex
# JWT format (header.payload.signature)
eyJ[a-zA-Z0-9_-]{10,}\\.eyJ[a-zA-Z0-9_-]{10,}\\.[a-zA-Z0-9_-]{10,}
```

**Examples**:
```typescript
// ❌ CRITICAL - Hardcoded JWT
const token = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c';

// ✅ CORRECT - Runtime token
const token = await this.authService.generateToken(user);
```

---

### 7. Supabase Keys

**Patterns**:
```regex
# Supabase anon key (public - safe for frontend)
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9\\.eyJpc3MiOiJzdXBhYmFzZSI

# Supabase service role key (private - backend only)
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9\\.eyJpc3MiOiJzdXBhYmFzZS1kZW1v.*role.*service_role
```

**Examples**:
```typescript
// ⚠️ CAUTION - Anon key is safe for frontend (public)
const supabase = createClient(
  'https://xxx.supabase.co',
  'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...' // Anon key - OK
);

// ❌ CRITICAL - Service role key exposed (backend only!)
const supabaseAdmin = createClient(
  'https://xxx.supabase.co',
  'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...service_role...' // NEVER expose!
);

// ✅ CORRECT - Use environment variables
const supabaseUrl = process.env.VITE_SUPABASE_URL;
const supabaseAnonKey = process.env.VITE_SUPABASE_ANON_KEY; // Frontend
const supabaseServiceKey = process.env.SUPABASE_SERVICE_ROLE_KEY; // Backend only
```

---

### 8. OAuth Client Secrets

**Patterns**:
```regex
# Google OAuth
[0-9]+-[a-zA-Z0-9_]{32}\\.apps\\.googleusercontent\\.com

# GitHub OAuth
[a-f0-9]{40}  # Client secret

# Facebook App Secret
[a-f0-9]{32}
```

**Examples**:
```typescript
// ❌ CRITICAL
const googleClientSecret = '1234567890-abc123def456ghi789jkl012mno345pqr.apps.googleusercontent.com';
const githubClientSecret = 'abcdef1234567890abcdef1234567890abcdef12';

// ✅ CORRECT
const googleClientSecret = process.env.GOOGLE_CLIENT_SECRET;
const githubClientSecret = process.env.GITHUB_CLIENT_SECRET;
```

---

### 9. Passwords in Code

**Patterns**:
```regex
# Password assignments
(password|passwd|pwd)['"][\\s]*[:=][\\s]*['"][^'"]{6,}['"]

# Hash/salt assignments
(hash|salt|secret)['"][\\s]*[:=][\\s]*['"][a-zA-Z0-9+/=]{20,}['"]
```

**Examples**:
```typescript
// ❌ CRITICAL
const adminPassword = 'Admin123!';
const jwtSecret = 'my-super-secret-key-123';
const encryptionKey = 'AES256-secret-key-for-encryption';

// ✅ CORRECT
const adminPassword = process.env.ADMIN_PASSWORD;
const jwtSecret = process.env.JWT_SECRET;
const encryptionKey = process.env.ENCRYPTION_KEY;
```

---

### 10. Email Service Credentials

**Patterns**:
```regex
# SMTP credentials
smtp_password['"][\\s]*[:=][\\s]*['"][^'"]{8,}['"]

# Mailgun API key
key-[a-f0-9]{32}
```

**Examples**:
```typescript
// ❌ CRITICAL
const emailConfig = {
  service: 'gmail',
  auth: {
    user: 'noreply@compileforge.com',
    pass: 'MyGmailPassword123'
  }
};

// ✅ CORRECT
const emailConfig = {
  service: process.env.EMAIL_SERVICE,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASSWORD
  }
};
```

---

### 11. Encryption Keys

**Patterns**:
```regex
# AES keys
[a-fA-F0-9]{32,64}

# Base64 encoded keys
[a-zA-Z0-9+/=]{40,}
```

**Examples**:
```typescript
// ❌ CRITICAL
const encryptionKey = 'abcdef1234567890abcdef1234567890';
const aesKey = Buffer.from('my-secret-32-byte-key-for-aes!', 'utf8');

// ✅ CORRECT
const encryptionKey = process.env.ENCRYPTION_KEY;
const aesKey = Buffer.from(process.env.AES_KEY, 'base64');
```

---

### 12. Generic Secrets

**Patterns**:
```regex
# Generic secret variables
(secret|token|key|password|credential)['"][\\s]*[:=][\\s]*['"][a-zA-Z0-9_-]{10,}['"]

# Configuration with secrets
config\\.secret.*=.*['"][^'"]{10,}['"]
```

---

## Files to Scan

### Always Scan
- `**/*.ts`, `**/*.js`, `**/*.tsx`, `**/*.jsx`
- `**/*.json` (except package-lock.json, pnpm-lock.yaml)
- `**/*.yml`, `**/*.yaml`
- `**/*.env*` (should be gitignored!)
- `**/*.sh`, `**/*.bash`
- `**/*.md` (documentation might have examples)
- `**/*.sql`

### Never Scan
- `node_modules/`
- `.git/`
- `dist/`, `build/`
- `*.lock` files
- Binary files

---

## Safe Patterns (Exclude from Detection)

### Environment Variable Usage
```typescript
// ✅ These are safe - not secrets
process.env.API_KEY
process.env['SECRET_TOKEN']
import.meta.env.VITE_SUPABASE_URL
Deno.env.get('DATABASE_URL')
```

### Test Fixtures
```typescript
// ✅ Safe - clearly marked as fake/test data
const mockApiKey = 'test-key-12345'; // Fake for testing
const EXAMPLE_TOKEN = 'sk_test_EXAMPLE_NOT_REAL';
```

### Documentation Examples
```markdown
<!-- ✅ Safe - clearly example/placeholder -->
```
STRIPE_API_KEY=sk_test_YOUR_KEY_HERE
DATABASE_URL=postgresql://user:password@localhost:5432/db
```
```

### Public Keys
```text
✅ Safe - public keys are meant to be shared
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
-----END PUBLIC KEY-----
```

---

## Detection Command

```bash
# Run secret detection
./scripts/secure-commit.sh --secrets-only

# Custom scan
rg -i '(password|secret|api[_-]?key|token).*[:=].*["\'][a-zA-Z0-9_-]{10,}["\']' \
  --type ts --type js --type json \
  --glob '!node_modules/**' \
  --glob '!dist/**'
```

---

## Remediation Steps

### If Secret Found:

1. **Immediate Actions**:
   ```bash
   # Remove from current commit
   git reset HEAD path/to/file

   # Remove from history (if already committed)
   git filter-branch --force --index-filter \
     "git rm --cached --ignore-unmatch path/to/file" HEAD
   ```

2. **Rotate Compromised Keys**:
   - Generate new API key/token immediately
   - Update environment variables
   - Revoke old key at provider

3. **Add to .env**:
   ```bash
   echo "API_KEY=new_key_here" >> .env
   echo "*.env" >> .gitignore
   ```

4. **Update Code**:
   ```typescript
   // Replace hardcoded value
   - const apiKey = 'STRIPE_SECRET_KEY_HERE';
   + const apiKey = process.env.API_KEY;
   ```

---

**Last Updated**: 2025-11-01
**Severity**: CRITICAL (blocks all commits)
**Related**: code-security.md, fix-suggestions.md
