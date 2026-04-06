# 08 — Compliance

## TL;DR

Implement audit trails (JSONL), data mapping, and retention policies from day one. LGPD and GDPR are not optional — fines start at 2% of revenue. The good news: most of it is just structured logging and documented processes.

---

## Phase: Solo

### LGPD/GDPR Basics

If you process personal data (you do), you must comply. Both laws share the same core principles:

| Principle | What it means | Your minimum action |
|-----------|--------------|-------------------|
| Lawful basis | You need a reason to process data | Document why you collect each field |
| Purpose limitation | Use data only for stated purpose | Don't repurpose email lists for marketing |
| Data minimization | Collect only what you need | Drop fields you don't use |
| Accuracy | Keep data correct | Let users update their profile |
| Storage limitation | Don't keep data forever | Retention policy + auto-delete |
| Security | Protect data appropriately | Encryption, access control, backups |
| Accountability | Prove you're compliant | Audit logs, documentation |

**LGPD enforcement in 2026:** Brazil's ANPD (National Data Protection Authority) has been actively fining since 2024. Priority targets: companies without a documented privacy program, companies that ignore data subject rights requests, and companies that fail to report breaches within 72 hours.

### Audit Trail (Day 1)

Every access to personal data should be logged. JSONL (one JSON object per line) is the simplest format that works.

```typescript
// lib/audit.ts
import { appendFileSync, statSync, renameSync } from 'fs';
import { join } from 'path';

const AUDIT_PATH = join(process.env.HOME || '/root', '.myapp/audit.log');
const MAX_SIZE = 10 * 1024 * 1024; // 10MB rotation

interface AuditEntry {
    timestamp: string;
    actor: string;        // who (user ID, API key, system)
    action: string;       // what (read, create, update, delete)
    resource: string;     // which resource (users, orders)
    resourceId: string;   // which record
    metadata?: Record<string, unknown>;
    ip?: string;
}

export function audit(entry: AuditEntry): void {
    const line = JSON.stringify({
        ...entry,
        timestamp: new Date().toISOString(),
    }) + '\n';

    // Rotate if too large
    try {
        const stats = statSync(AUDIT_PATH);
        if (stats.size > MAX_SIZE) {
            renameSync(AUDIT_PATH, `${AUDIT_PATH}.${Date.now()}`);
        }
    } catch {}

    appendFileSync(AUDIT_PATH, line, { mode: 0o600 });
}

// Usage
audit({
    actor: 'user_123',
    action: 'read',
    resource: 'clients',
    resourceId: 'cli_456',
    ip: req.ip,
});
```

**What to log:**
- Who accessed what data, when
- Who modified what data, when
- Who deleted what data, when
- Login attempts (success and failure)
- API key usage
- Data exports

**What NOT to log:**
- The actual personal data itself (don't log "read user email john@example.com")
- Passwords, tokens, secrets
- Health or biometric data in plain text

### Privacy Policy

You need one. It must state:
1. What data you collect and why
2. How long you keep it
3. Who you share it with (including processors like cloud providers)
4. How users can exercise their rights (access, deletion, portability)
5. Your contact information

**Template structure:**

```markdown
1. Data Controller: [Your company name, CNPJ/VAT, contact]
2. Data We Collect: [List each type with purpose]
3. Legal Basis: [Consent, contract, legitimate interest per type]
4. Data Processors: [Cloud providers, email services, analytics]
5. International Transfers: [If data leaves BR/EU, under what safeguards]
6. Retention: [How long each data type is kept]
7. Your Rights: [Access, correction, deletion, portability]
8. How to Exercise Rights: [Email, form, process]
9. DPO Contact: [If applicable]
10. Updates: [How you notify changes]
```

---

## Phase: Small Team

### Data Mapping

Document every piece of personal data you process. This is required by both LGPD (Art. 37) and GDPR (Art. 30).

```markdown
| Data Field | Source | Purpose | Legal Basis | Retention | Shared With |
|-----------|--------|---------|-------------|-----------|-------------|
| Name | Registration form | Service delivery | Contract | Account lifetime + 5yr | None |
| Email | Registration form | Login, notifications | Contract | Account lifetime + 5yr | SendGrid |
| Phone | Optional profile | 2FA, support | Consent | Until withdrawn | Twilio |
| IP address | Server logs | Security, abuse prevention | Legitimate interest | 90 days | None |
| Payment info | Checkout | Billing | Contract | Per tax law (5yr BR) | Stripe |
| Usage analytics | Application | Product improvement | Legitimate interest | 12 months | None |
| AI prompts | Chat feature | Service delivery | Contract | 30 days | Anthropic |
```

**Key fields for each entry:**
- What data
- Where it comes from
- Why you need it
- Legal basis (consent, contract, legitimate interest)
- How long you keep it
- Who else sees it

### Retention Policies

Data you keep forever is data that can leak forever. Define retention periods and enforce them with automated deletion.

```sql
-- Retention policy enforcement (run nightly via cron)

-- Delete inactive user accounts after 2 years
DELETE FROM users
WHERE last_login < NOW() - INTERVAL '2 years'
  AND status = 'inactive';

-- Anonymize old audit logs after 5 years
UPDATE audit_logs
SET actor = 'anonymized', ip = NULL, metadata = '{}'
WHERE timestamp < NOW() - INTERVAL '5 years';

-- Delete old server logs after 90 days
DELETE FROM server_logs
WHERE created_at < NOW() - INTERVAL '90 days';

-- Archive old invoices (keep for tax compliance)
-- Don't delete — move to cold storage after 6 years
```

| Data type | Suggested retention | Reason |
|-----------|-------------------|--------|
| Active user data | Account lifetime | Service delivery |
| Inactive accounts | 2 years after last login | Then anonymize or delete |
| Server logs | 90 days | Security analysis |
| Audit trail | 5 years | Legal compliance (LGPD Art. 37) |
| Financial records | 5-6 years | Tax obligations |
| AI conversation logs | 30 days | Debugging, then delete |
| Marketing consent | Until withdrawal + 30 days | Proof of consent |
| Backup data | 30 days | Match primary retention |

### Data Subject Rights

Both LGPD and GDPR guarantee these rights. You must respond within 15 days (LGPD) or 30 days (GDPR).

| Right | What the user can ask | Your response |
|-------|----------------------|---------------|
| Access | "What data do you have about me?" | Export their data as JSON/CSV |
| Correction | "My name is wrong, fix it" | Update the record |
| Deletion | "Delete my account and data" | Delete or anonymize |
| Portability | "Give me my data in a portable format" | Export as JSON/CSV |
| Restriction | "Stop processing my data" | Freeze the account |
| Objection | "I object to this processing" | Stop the specific processing |

**Implementation:**

```typescript
// Data export endpoint
app.get('/api/me/data-export', auth, async (req, res) => {
    const userData = await db.query(`
        SELECT u.*, 
               json_agg(DISTINCT o.*) as orders,
               json_agg(DISTINCT l.*) as audit_logs
        FROM users u
        LEFT JOIN orders o ON o.user_id = u.id
        LEFT JOIN audit_logs l ON l.actor = u.id::text
        WHERE u.id = $1
        GROUP BY u.id
    `, [req.userId]);

    // Log the export itself
    audit({
        actor: req.userId,
        action: 'data_export',
        resource: 'users',
        resourceId: req.userId,
    });

    res.json(userData.rows[0]);
});

// Account deletion endpoint
app.delete('/api/me', auth, async (req, res) => {
    await db.query('BEGIN');

    // Anonymize, don't hard-delete (keep financial records)
    await db.query(`
        UPDATE users SET
            name = 'Deleted User',
            email = 'deleted_' || id || '@deleted.local',
            phone = NULL,
            deleted_at = NOW()
        WHERE id = $1
    `, [req.userId]);

    // Delete non-essential data
    await db.query('DELETE FROM sessions WHERE user_id = $1', [req.userId]);
    await db.query('DELETE FROM preferences WHERE user_id = $1', [req.userId]);

    await db.query('COMMIT');

    audit({
        actor: req.userId,
        action: 'account_deletion',
        resource: 'users',
        resourceId: req.userId,
    });

    res.json({ status: 'deleted' });
});
```

---

## Phase: Growth

### Breach Notification (72 Hours)

Both LGPD and GDPR require breach notification within 72 hours. Have a documented process before you need it.

**Breach response checklist:**

```
Hour 0-2: Detection and Assessment
  [ ] Confirm the breach is real (not a false alarm)
  [ ] Identify what data was affected
  [ ] Identify how many people affected
  [ ] Classify severity (high/medium/low)
  [ ] Contain the breach (revoke access, patch vulnerability)

Hour 2-24: Investigation
  [ ] Preserve evidence (logs, screenshots)
  [ ] Determine root cause
  [ ] Assess ongoing risk
  [ ] Draft notification to authority (ANPD for LGPD, DPA for GDPR)

Hour 24-72: Notification
  [ ] Notify supervisory authority (ANPD/DPA)
  [ ] Notify affected individuals (if high risk)
  [ ] Document everything for accountability record

Post-72h: Remediation
  [ ] Fix the root cause
  [ ] Review and improve security measures
  [ ] Update incident response procedures
  [ ] Conduct postmortem with team
```

**ANPD notification (LGPD Art. 48) must include:**
- Description of the nature of the personal data affected
- Information about the data subjects involved
- Technical and security measures used
- Risks related to the incident
- Reasons for delay (if notified after 72 hours)
- Measures taken to reverse or mitigate effects

### DPO (Data Protection Officer)

**LGPD:** Every company that processes personal data must appoint a DPO (encarregado). For small companies, this can be the founder.

**GDPR:** Required if you process data at scale or handle sensitive data. For most small startups, optional but recommended.

**For startups <15 people:** The founder or CTO is the DPO. Document the appointment. Publish contact information in your privacy policy.

### AI and Data Processing

If you use LLMs (Claude, GPT, etc.) with user data, additional compliance requirements apply:

| Concern | Requirement | Action |
|---------|------------|--------|
| Data transfer | LLM API sends data outside BR/EU | Document in RIPD, get DPA from provider |
| Purpose limitation | Only send necessary data | Sanitize prompts, remove PII when possible |
| Transparency | Users must know AI processes their data | Disclose in privacy policy |
| Retention | Don't train on user data | Use providers that guarantee no training |
| Audit | Log what was sent to LLM | Log prompt metadata (not content) |

**Anthropic DPA:** Anthropic provides a Data Processing Agreement for API customers. Claude does not train on API inputs. Document this in your data mapping.

### RIPD (LGPD Impact Assessment)

LGPD Art. 38 allows ANPD to request a RIPD (Relatorio de Impacto a Protecao de Dados Pessoais). Having one pre-written shows maturity.

A RIPD documents:
1. Description of processing activities
2. Types of personal data collected
3. Methodology and mechanisms for processing
4. Risk assessment and mitigation measures
5. Safeguards, security measures, and mechanisms

You don't need to publish it — but you must produce it if ANPD asks.

---

## Decision Matrix

```
Q: Do I need to comply with LGPD/GDPR?
  Process personal data of BR residents → LGPD applies
  Process personal data of EU residents → GDPR applies
  Both → Comply with both (they're very similar)
  Neither → You still should. It's good practice.

Q: What's the minimum viable compliance?
  [ ] Privacy policy published
  [ ] Audit trail logging
  [ ] Data mapping document
  [ ] Retention policy (documented + enforced)
  [ ] Data subject rights process (access, deletion)
  [ ] Breach notification procedure
  [ ] DPO appointed (can be the founder)

Q: Do I need a DPO?
  LGPD → Yes (always, but can be the founder)
  GDPR → Depends on scale and data type

Q: Do I need a RIPD?
  LGPD → Not proactively, but have one ready
  GDPR → DPIA required for high-risk processing

Q: What about AI/LLM compliance?
  [ ] DPA signed with LLM provider
  [ ] Disclosed in privacy policy
  [ ] Prompt data sanitized (remove PII when possible)
  [ ] Retention policy for AI logs (30 days recommended)
```

---

## Sources

- [LGPD Full Text (Lei 13.709/2018)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
- [GDPR Full Text](https://gdpr-info.eu/)
- [ANPD — Brazilian Data Protection Authority](https://www.gov.br/anpd/)
- [ANPD Breach Notification Guide](https://www.gov.br/anpd/pt-br/assuntos/incidentes-de-seguranca)
- [Anthropic Data Processing Agreement](https://www.anthropic.com/policies/data-processing-agreement)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [ICO — Data Protection Impact Assessments](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/)
