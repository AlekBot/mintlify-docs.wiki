mintLee — DigCargo Onboarding and Contract Automation (Unified Documentation Suite)

Version: v1.0
Maintainer: Digital Cargo Management, Inc.
Distribution: GitHub (primary) → Mintly (synchronized for stakeholders)
Jurisdiction and venue: California; exclusive venue in Sacramento County, California

---

Table of contents

1. Executive summary (PDF-ready)
2. Contract package (Master SaaS, DPA, Carrier, Insurance, SLA, Evidence Appendix)
3. Mapping and Google Apps Script (mapping.csv, initializer.gs, onboard_merge.gs)
4. Enrichment specification and governance
5. Trigger matrix (CSV)
6. UI prototype (onboarding_dashboard.html)
7. OpenAPI specification (openapi-enrichment-contracts.yaml)
8. SDK (Node.js) and Postman collection
9. Server stub (Express)
10. Sample submissions and unit tests
11. Artifacts (evidence and audit stubs)
12. Legal review documents
13. Operations and monitoring (specs and runbooks)
14. Design specifications
15. Sprint plan (milestones)
16. Cover sheet and sign-off agenda
17. Quickstart (mintLee format)
18. Directory tree (GitHub → Mintly)


---

1. Executive summary (PDF-ready)

# Executive Summary — DigCargo SaaS Services Agreement

**Company:** Digital Cargo Management, Inc.  
**Address:** 76 Bretton Way, Mandeville, LA 70471  

**Customer:** {{CUSTOMER_LEGAL_NAME}}  
**Address:** {{CUSTOMER_ADDRESS}}  

**Effective Date:** {{EFFECTIVE_DATE}}  
**Trial Period:** {{TRIAL_PERIOD_DAYS}} days free  
**Initial Term:** {{INITIAL_SERVICE_TERM_MONTHS}} months after trial

---

## Services
- Access to DigCargo TMS (web + mobile)
- Load management, dispatch, tracking, digital document storage
- Customer subdomain: {{CUSTOMER_SUBDOMAIN}}
- Driver app access, integrations, web-based training

---

## Fees
- ${{MONTHLY_FEE_PER_USER}} per user / month (advance billing)
- Implementation Fee: ${{IMPLEMENTATION_FEE}}
- Pricing Tier: {{SELECTED_TIER}} (Range: {{PRICING_RANGE}})

---

## SLA & Support
- SLA Target: {{SLA_TARGET}}
- Support Level: {{SUPPORT_LEVEL}}
- Credits: Sliding scale per Exhibit 3

---

## Legal & Compliance
- Governing Law: California
- Venue: Sacramento County, California
- Data Processing Addendum attached
- Carrier & Insurance Addenda attached

---

## Signatures
**Company:** Digital Cargo Management, Inc.  
Authorized: Seth Schklar, COO

**Customer:** {{CUSTOMER_LEGAL_NAME}}  
Authorized: {{AUTHORIZED_SIGNER_NAME}}, {{AUTHORIZED_SIGNER_TITLE}}


---

2. Contract package (Master SaaS, DPA, Carrier, Insurance, SLA, Evidence Appendix)

2.1 Front matter metadata (embedded JSON)

{
  "template_version": "v1.0",
  "company_name": "Digital Cargo Management, Inc.",
  "company_address": "76 Bretton Way, Mandeville, LA 70471",
  "governing_state": "California",
  "venue_county": "Sacramento County",
  "requires_legal_review": true
}


2.2 Master SaaS Services Agreement

Parties: Digital Cargo Management, Inc. (“Company”) and Customer (“Customer”).
Effective date: {{EFFECTIVE_DATE}}.
Services: Company provides access to the DigCargo Transportation Management System (TMS) via web and mobile, including load management, dispatch, tracking, status updates, customer subdomain, driver app access, digital document storage, integrations (subject to Customer’s third‑party access), and web‑based training (the “Services”).
Trial and term: {{TRIAL_PERIOD_DAYS}}‑day free trial; initial service term {{INITIAL_SERVICE_TERM_MONTHS}} months following trial. The Agreement renews automatically for successive terms of equal duration unless either party provides at least thirty (30) days’ prior written notice of non‑renewal.
Fees and billing: Customer pays ${{MONTHLY_FEE_PER_USER}} per user per month, billed monthly in advance, plus any implementation fee of ${{IMPLEMENTATION_FEE}}. Invoices due net‑30; late interest at 1.5% per month or the legal maximum. Customer is responsible for all taxes associated with the Services, excluding Company’s income tax. Company may change fees at the end of the initial service term on thirty (30) days’ prior notice.
Service levels and credits: SLA target {{SLA_TARGET}}; credits per Exhibit 3. Service credits are Customer’s sole monetary remedy for SLA failures.
Customer responsibilities: Customer obtains and maintains necessary equipment and connectivity, secures accounts and passwords, ensures authorized use, and complies with Company policies and applicable laws. Customer indemnifies Company for claims arising from misuse.
Restrictions: Customer will not reverse engineer, decompile, modify, timeshare, or remove proprietary notices from the Services or software.
Confidentiality: Each party will protect the other’s Proprietary Information and will not use or disclose it except as necessary to perform under this Agreement. Confidentiality obligations last five (5) years after disclosure, except for Customer Data and trade secrets as required by law.
Data use: Company may collect and analyze usage data and de‑identified Customer Data to improve Services. Company will not disclose Customer Data except as permitted in the DPA or in aggregated/de‑identified form.
Warranties: Company will use commercially reasonable efforts consistent with industry standards. Except as expressly provided, Services are provided “AS IS.” Company does not warrant uninterrupted or error‑free operation beyond the SLA.
Indemnity: Company will defend and indemnify Customer against third‑party claims that the Services infringe U.S. patents, copyrights, or trade secrets, subject to standard conditions. Customer will indemnify Company for claims arising from Customer Data, misuse, or violation of law.
Limitation of liability: Except for bodily injury or willful misconduct, neither party will be liable for indirect, incidental, special, exemplary, or consequential damages. Aggregate liability will not exceed fees paid by Customer to Company for the Services in the twelve (12) months prior to the event giving rise to liability.
Termination: Either party may terminate for material breach with thirty (30) days’ written notice and opportunity to cure; Company may terminate immediately for nonpayment. Customer pays for Services through the last day Services are provided.
Governing law and venue: California law; exclusive venue in the state and federal courts located in Sacramento County, California.
Miscellaneous: Notices; assignment (Customer requires consent; Company may assign); entire agreement; amendments in writing; no agency; attorneys’ fees to prevailing party.

2.3 Data Processing Addendum (DPA)

Roles and scope: Customer is Controller; Company is Processor, processing Personal Data solely to provide the TMS, integrations, analytics, support, and related services.
Security and controls: Administrative, technical, and physical safeguards including encryption in transit and at rest, role‑based access control, logging and monitoring, vulnerability management, and backups.
Subprocessors: Customer authorizes Company to engage subprocessors. Company will maintain a current list and notify Customer of material changes. Subprocessors are bound to equivalent protections.
Data subject rights: Company will assist Customer in responding to data subject requests to the extent required by law and feasible given Company’s role. Company will notify Customer of direct requests unless prohibited by law.
Breach notification: Company will notify Customer without undue delay upon becoming aware of a security incident affecting Personal Data, with available details and remediation steps.
Return or deletion: At termination, Company will, at Customer’s choice, return or securely delete Customer Data within {{DATA_RETURN_DAYS}} days, except where retention is required by law.
California privacy: Company will assist with CCPA/CPRA obligations as applicable and will not sell Personal Data.

2.4 Addendum A — Carrier Addendum

Carrier representations: Carrier holds required operating authority, permits, and registrations and will provide proof upon request.
Driver qualifications: Carrier will ensure drivers meet licensing, training, and safety requirements and will maintain driver records.
Cargo liability: Carrier is responsible for cargo loss/damage per applicable law and contract limits and will maintain cargo insurance per Addendum B.
Data sharing: Carrier consents to operational data sharing for TMS functionality and will comply with the DPA.
Safety and compliance: Carrier will comply with FMCSA, DOT, OSHA, and California regulatory requirements and will notify Company of regulatory actions affecting operations.

2.5 Addendum B — Insurance & Regulatory Requirements

Insurance minimums (counsel to confirm):

• Auto Liability: $1,000,000 per occurrence
• Cargo Insurance: $100,000 per occurrence
• General Liability: $1,000,000 per occurrence
• Workers’ Compensation: statutory limits per California law
• Umbrella/Excess: $2,000,000 (recommended)


Certificates: Carrier must provide Certificates of Insurance (COI) naming Company as certificate holder and additional insured where required. COIs must be provided prior to onboarding and on renewal.
Noncompliance: Company may suspend or terminate access for failure to maintain required insurance or regulatory compliance.

2.6 Exhibit 1 — Services

• Web TMS: load creation, dispatch, tracking, status updates
• Mobile driver app: pickup/delivery confirmations, document capture, GPS tracking
• Customer subdomain: customername.digcargo.com
• Digital document storage and retrieval
• Integrations: EDI, TMS connectors, telematics APIs (subject to Customer third‑party access)
• Web‑based training and onboarding sessions


2.7 Exhibit 2 — Implementation (milestones)

| Milestone | Description            | Target Date              | Acceptance Criteria      |
|-----------|------------------------|--------------------------|--------------------------|
| Kickoff   | Project kickoff        | {{MILESTONE_KICKOFF_DATE}} | Kickoff notes signed     |
| Migration | Import of legacy data  | {{MILESTONE_MIGRATION_DATE}} | Sample import validated  |
| UAT       | User acceptance testing| {{MILESTONE_UAT_DATE}}      | UAT signoff by Customer  |
| Go-Live   | Production enablement  | {{GO_LIVE_DATE}}            | Go-live approval         |


2.8 Exhibit 3 — Operational SLA (summary)

Targets: 98.0%, 99.0%, 99.5% monthly uptime (scheduled maintenance with 48 hours’ notice excluded).
Response targets: Critical / High / Normal per selected tier.
Credit sliding scale:

| Uptime Achieved                 | Basic Credit | Standard Credit | Premium Credit |
|---------------------------------|--------------|-----------------|----------------|
| ≥ SLA Target                    | 0%           | 0%              | 0%             |
| SLA − 0.5% to SLA − 0.1%        | 5%           | 2%              | 1%             |
| SLA − 1.0% to SLA − 0.6%        | 10%          | 5%              | 2%             |
| SLA − 2.0% to SLA − 1.1%        | 20%          | 10%             | 5%             |
| > SLA − 2.0%                    | 50%          | 25%             | 10%            |


Claims: Customer submits claim within 30 days of month‑end with logs; Company validates within 30 days; credits applied to next invoice within 60 days.

2.9 Evidence & Audit Appendix

• FMCSA snapshot: {{FMCSA_SNAPSHOT_URL}}
• SOS filing: {{SOS_FILING_URL}}
• Operating authority doc: {{OPERATING_AUTHORITY_DOC_URL}}
• Insurance COI: {{INSURANCE_CERTIFICATE_URL}}
• Audit JSON (automated enrichment snapshot): {{AUDIT_JSON_URL}}


---

3. Mapping and Google Apps Script

3.1 mapping.csv (full)

form_variable,contract_placeholder,data_type,required,validation_regex,default_value,notes
company_legal_name,{{COMPANY_NAME}},string,TRUE,^. {2,}$,,Legal entity name
company_dba,{{COMPANY_DBA}},string,FALSE,,,"Optional trade name"
company_address,{{COMPANY_ADDRESS}},string,TRUE,^. {5,}$,,"Street, city, state, ZIP"
company_contact_name,{{COMPANY_CONTACT_NAME}},string,TRUE,^[A-Za-z\-\s\.]{2,}$,,"Primary company contact"
company_contact_email,{{COMPANY_CONTACT_EMAIL}},string,TRUE,^[^\s@]+@[^\s@]+\.[^\s@]+$,,Used for contract delivery
company_contact_phone,{{COMPANY_CONTACT_PHONE}},string,TRUE,^\+?[0-9\-\s`\(\)]{7,20}$,,E.164 preferred
customer_legal_name,{{CUSTOMER_LEGAL_NAME}},string,TRUE,^. {2,}$,,Customer legal entity
customer_dba,{{CUSTOMER_DBA}},string,FALSE,,,"Optional"
customer_address,{{CUSTOMER_ADDRESS}},string,TRUE,^. {5,}$,,Mailing address
customer_contact_name,{{CUSTOMER_CONTACT_NAME}},string,TRUE,^[A-Za-z\-\s\.]{2,}$,,
customer_contact_email,{{CUSTOMER_CONTACT_EMAIL}},string,TRUE,^[^\s@]+@[^\s@]+\.[^\s@]+$,, 
customer_contact_phone,{{CUSTOMER_CONTACT_PHONE}},string,TRUE,^\+?[0-9\-\s\(\)`]{7,20}$,,
billing_contact_name,{{BILLING_CONTACT_NAME}},string,TRUE,^. {2,}$,,
billing_contact_email,{{BILLING_CONTACT_EMAIL}},string,TRUE,^[^\s@]+@[^\s@]+\.[^\s@]+$,, 
billing_method,{{BILLING_METHOD}},string,TRUE,^(Credit Card|ACH|Invoice `\(Net 30\)`|Other)$,Invoice (Net 30),Normalized options
trial_period_days,{{TRIAL_PERIOD_DAYS}},integer,TRUE,^\d{1,3}$,30,Default 30
initial_service_term_months,{{INITIAL_SERVICE_TERM_MONTHS}},integer,TRUE,^\d{1,3}$,6,Default 6
selected_tier,{{SELECTED_TIER}},string,TRUE,^(Basic|Standard|Premium|Custom)$,Standard,
monthly_fee_per_user,{{MONTHLY_FEE_PER_USER}},currency,TRUE,^\d+(\.\d{1,2})?$,150.00,USD numeric only
pricing_range,{{PRICING_RANGE}},string,TRUE,^\$[0-9]+–\$[0-9]+$,$150–$199,Normalized range
sla_target,{{SLA_TARGET}},string,TRUE,^(98.0%|99.0%|99.5%|99.9%|Custom)$,99.5%,
support_level,{{SUPPORT_LEVEL}},string,TRUE,^(Weekdays 8am–5pm PT|Weekdays 8am–6pm PT|24/7 critical support|Custom)$,Weekdays 8am–6pm PT,
implementation_fee,{{IMPLEMENTATION_FEE}},currency,TRUE,^\d+(\.\d{1,2})?$,0.00,
service_capacity_notes,{{SERVICE_CAPACITY_NOTES}},string,FALSE,,,"Free text"
sso_required,{{SSO_REQUIRED}},boolean,TRUE,^(true|false)$,false,Boolean
sso_provider,{{SSO_PROVIDER}},string,FALSE,,,"Conditional if SSO required"
allowed_ips,{{ALLOWED_IPS}},string,FALSE,^[0-9\./,\s]+$,,CIDR list comma separated
admin_users,{{ADMIN_USERS}},string,TRUE,^[\s\S]{3,}$,,"Comma separated name <email>"
mfa_required,{{MFA_REQUIRED}},boolean,TRUE,^(true|false)$,true,
data_migration_required,{{DATA_MIGRATION_REQUIRED}},boolean,TRUE,^(true|false)$,false,
migration_window,{{MIGRATION_WINDOW}},string,FALSE,^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$,,ISO8601
monitoring_endpoints,{{MONITORING_ENDPOINTS}},string,FALSE,^(https?://).+,,Comma separated URLs
is_carrier,{{IS_CARRIER}},boolean,TRUE,^(true|false)$,false,
operating_authority_doc_url,{{OPERATING_AUTHORITY_DOC_URL}},file_url,FALSE,^(https?://).+,,Secure file URL
insurance_certificate_url,{{INSURANCE_CERTIFICATE_URL}},file_url,FALSE,^(https?://).+,,Secure file URL
insurance_limits_confirmed,{{INSURANCE_LIMITS_CONFIRMED}},string,FALSE,^(Meets minimums|Will upgrade|Exempt)$,Meets minimums,
regulatory_compliance_notes,{{REGULATORY_COMPLIANCE_NOTES}},string,FALSE,,,
dpa_required,{{DPA_REQUIRED}},boolean,TRUE,^(true|false)$,true,
authorized_signer_name,{{AUTHORIZED_SIGNER_NAME}},string,TRUE,^. {2,}$,,
authorized_signer_title,{{AUTHORIZED_SIGNER_TITLE}},string,TRUE,^. {2,}$,,
authorized_signer_email,{{AUTHORIZED_SIGNER_EMAIL}},string,TRUE,^[^\s@]+@[^\s@]+\.[^\s@]+$,, 
signature_method,{{SIGNATURE_METHOD}},string,TRUE,^(E-signature `\(DocuSign/Adobe Sign\)`|Wet ink|Other)$,E-signature (DocuSign/Adobe Sign),
esign_provider,{{ESIGN_PROVIDER}},string,FALSE,,DocuSign,Conditional
go_live_approval,{{GO_LIVE_APPROVAL}},string,TRUE,^(Approve go-live|Request changes|Hold)$,Approve go-live,
additional_notes,{{ADDITIONAL_NOTES}},string,FALSE,,,
data_return_days,{{DATA_RETURN_DAYS}},integer,TRUE,^\d{1,4}$,30,
fmCSA_snapshot_url,{{FMCSA_SNAPSHOT_URL}},file_url,FALSE,^(https?://).+,,Evidence attachment
sos_filing_url,{{SOS_FILING_URL}},file_url,FALSE,^(https?://).+,,Evidence attachment
audit_json_url,{{AUDIT_JSON_URL}},file_url,FALSE,^(https?://).+,,Evidence attachment


3.2 initializer.gs (one-time Sheet setup)

/**
 * initializer.gs — one-time setup script
 * - Creates sheets
 * - Imports mapping.csv
 * - Installs onFormSubmit trigger
 */

const MAPPING_CSV = `form_variable,contract_placeholder,data_type,required,validation_regex,default_value,notes
company_legal_name,{{COMPANY_NAME}},string,TRUE,^. {2,}$,,"Legal entity name"
customer_legal_name,{{CUSTOMER_LEGAL_NAME}},string,TRUE,^. {2,}$,,"Customer legal entity"
monthly_fee_per_user,{{MONTHLY_FEE_PER_USER}},currency,TRUE,^\d+(\.\d{1,2})?$,150.00,USD numeric only
sla_target,{{SLA_TARGET}},string,TRUE,^(98.0%|99.0%|99.5%|99.9%|Custom)$,99.5%,
selected_tier,{{SELECTED_TIER}},string,TRUE,^(Basic|Standard|Premium|Custom)$,Standard,
implementation_fee,{{IMPLEMENTATION_FEE}},currency,TRUE,^\d+(\.\d{1,2})?$,0.00,
authorized_signer_name,{{AUTHORIZED_SIGNER_NAME}},string,TRUE,^. {2,}$,,
authorized_signer_email,{{AUTHORIZED_SIGNER_EMAIL}},string,TRUE,^[^\s@]+@[^\s@]+\.[^\s@]+$,, 
insurance_certificate_url,{{INSURANCE_CERTIFICATE_URL}},file_url,FALSE,^(https?://).+,,Evidence attachment
operating_authority_doc_url,{{OPERATING_AUTHORITY_DOC_URL}},file_url,FALSE,^(https?://).+,,Evidence attachment
data_return_days,{{DATA_RETURN_DAYS}},integer,TRUE,^\d{1,4}$,30,`;

function initSetup() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const mappingSheet = ss.getSheetByName('mapping') || ss.insertSheet('mapping');
  const responsesSheet = ss.getSheetByName('Form Responses 1') || ss.insertSheet('Form Responses 1');
  const payloadSheet = ss.getSheetByName('contract_payload') || ss.insertSheet('contract_payload');
  importCsvToSheet(mappingSheet, MAPPING_CSV);
  payloadSheet.clear();
  payloadSheet.appendRow(['timestamp', 'status', 'payload_json']);
  installOnSubmitTrigger_('handleFormSubmit');
  SpreadsheetApp.getUi().alert('Initializer completed.');
}

function importCsvToSheet(sheet, csvText) {
  sheet.clear();
  const rows = Utilities.parseCsv(csvText);
  sheet.getRange(1, 1, rows.length, rows[0].length).setValues(rows);
}

function installOnSubmitTrigger_(functionName) {
  const triggers = ScriptApp.getProjectTriggers();
  triggers.forEach(t => ScriptApp.deleteTrigger(t));
  ScriptApp.newTrigger(functionName)
    .forSpreadsheet(SpreadsheetApp.getActiveSpreadsheet())
    .onFormSubmit()
    .create();
}


3.3 onboard_merge.gs (validation, enrichment stub, webhook)

/**
 * onboard_merge.gs — bound Apps Script
 * - Validates form submission
 * - Normalizes fields
 * - Enrichment stub (replace with real connectors)
 * - Writes payload
 * - Triggers contract webhook
 */

const CONTRACT_WEBHOOK_URL = 'https://example.com/contract-webhook';
const CONTRACT_PAYLOAD_SHEET = 'contract_payload';

function handleFormSubmit(e) {
  try {
    const data = extractFormData(e);
    const validation = validateFormData(data);
    if (!validation.ok) {
      return writePayload({ status: 'validation_error', errors: validation.errors, raw: data });
    }
    const normalized = normalizeFormData(data);
    if (!(normalized.dpa_required === true || String(normalized.dpa_required).toLowerCase() === 'true')) {
      return writePayload({ status: 'consent_missing', raw: normalized });
    }
    const enrichment = enrichCandidate(normalized);
    const merged = mergeNormalizedAndEnrichment(normalized, enrichment);
    merged.CONFIDENCE_SCORE = computeConfidenceScore(merged);
    merged.NEEDS_MANUAL_REVIEW = (merged.CONFIDENCE_SCORE < 50) || (enrichment.riskFlags && enrichment.riskFlags.length > 0);
    writePayload({ status: 'ready', payload: merged });
    triggerContractWebhook(merged);
  } catch (err) {
    writePayload({ status: 'error', error: err.toString() });
  }
}

function extractFormData(e) {
  const nv = e.namedValues || {};
  const out = {};
  for (const k in nv) out[k] = nv[k][0];
  return out;
}

function validateFormData(d) {
  const errs = [];
  if (!(d['Company Legal Name'] || '').trim()) errs.push('company_legal_name missing');
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d['Company Contact Email'] || '')) errs.push('company_contact_email invalid');
  if (!(d['Customer Legal Name'] || '').trim()) errs.push('customer_legal_name missing');
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d['Customer Primary Contact Email'] || '')) errs.push('customer_contact_email invalid');
  return { ok: errs.length === 0, errors: errs };
}

function normalizeFormData(d) {
  const o = {};
  Object.keys(d).forEach(k => o[k] = typeof d[k] === 'string' ? d[k].trim() : d[k]);
  return o;
}

function enrichCandidate(n) {
  return {
    candidates: [{
      id: 'CAND-STUB',
      legalName: n['Customer Legal Name'] || n['Company Legal Name'],
      usdot: n['USDOT'] || '',
      address: n['Customer Address'] || '',
      phone: n['Customer Primary Contact Phone'] || '',
      source: 'STUB',
      confidence: 75
    }],
    finalMatch: { id: 'CAND-STUB', confidence: 75 },
    riskFlags: [],
    rawSources: { stub: { note: 'replace with real connectors (FMCSA, SOS, phone, insurance)' } }
  };
}

function mergeNormalizedAndEnrichment(n, e) {
  const m = {};
  Object.assign(m, n);
  if (e && e.finalMatch) {
    m.MATCH_ID = e.finalMatch.id;
    m.MATCH_CONFIDENCE = e.finalMatch.confidence;
  }
  return m;
}

function computeConfidenceScore(m) {
  let s = 0;
  if (m['USDOT']) s += 50;
  if ((m['Customer Legal Name'] || '').length > 1) s += 30;
  if ((m['Customer Address'] || '').length > 5) s += 20;
  return Math.min(100, s);
}

function writePayload(obj) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName(CONTRACT_PAYLOAD_SHEET) || ss.insertSheet(CONTRACT_PAYLOAD_SHEET);
  sh.appendRow([new Date().toISOString(), obj.status, JSON.stringify(obj)]);
}

function triggerContractWebhook(payload) {
  try {
    UrlFetchApp.fetch(CONTRACT_WEBHOOK_URL, {
      method: 'post',
      contentType: 'application/json',
      payload: JSON.stringify(payload),
      muteHttpExceptions: true
    });
  } catch (err) {
    writePayload({ status: 'webhook_error', error: err.toString() });
  }
}


---

4. Enrichment specification and governance

4.1 Enrichment specification

Purpose: Automated identity correlation and compliance enrichment for onboarding, ensuring auditability, provenance, risk management, and operational consistency.

Architecture:

• Ingestion: FMCSA SAFER/MCMIS, State SOS filings, phone lookup, public web, optional commercial enrichment.
• Normalization: names (case/punctuation), addresses (USPS/libpostal), phones (E.164), dates (ISO8601).
• Matching: deterministic (USDOT, MC, SOS IDs) + fuzzy (name, address) + weighted scoring.
• Evidence store: raw payloads (HTML/PDF/JSON) in secure object storage with signed URLs.
• Audit store: enrichment_run_id, timestamp, input, candidates, final_match, confidence_score, risk_flags, operator_override.
• Cache: FMCSA 24h; SOS 7d; phone 30d (respect vendor TTLs).
• Governance: consent capture, minimization, retention, encryption, RBAC, subprocessors list, dispute & correction workflow.


Heuristics (weights):

• Exact USDOT/MC: +50
• Exact SOS ID: +50
• Exact normalized legal name: +30
• Address match (street + ZIP): +25
• Phone match: +20
• Email domain match: +15
• Negative signals (revoked, out‑of‑service, expired insurance): −40 to −80


Confidence bands:

• High ≥80: auto‑populate
• Medium 50–79: user confirmation
• Low <50: manual review


Risk flags: FMCSA out‑of‑service; insurance expired; high BASICs; bankruptcy; conflicting legal names.

Audit JSON schema (example):

{
  "enrichment_run_id": "enr-9a8b7c",
  "timestamp": "2026-01-15T12:34:56Z",
  "input": {
    "submitter_email": "ops@acme.example",
    "submitter_ip": "203.0.113.45",
    "consent": true,
    "inputs": {
      "company_name": "Acme Transport LLC",
      "usdot": "1234567",
      "email": "ops@acme.example",
      "phone": "+15551234567",
      "address": "123 Main St, Sacramento, CA 95814",
      "state": "CA",
      "is_carrier": true
    }
  },
  "candidates": [
    {
      "candidate_id": "cnd-1",
      "legal_name": "Acme Transport LLC",
      "confidence": 92,
      "source": "FMCSA"
    }
  ],
  "final_match": {
    "candidate_id": "cnd-1",
    "confidence": 92
  },
  "confidence_score": 92,
  "risk_flags": []
}


4.2 Governance checklist

• Consent: Explicit capture before enrichment; store timestamp and IP.
• Minimization: Only store fields required for contract and compliance.
• Retention: Raw enrichment payloads 13 months; normalized profiles 5 years; audit logs 7 years; logs 90 days.
• Access control: RBAC for PII and audit artifacts; encryption at rest and in transit.
• Subprocessors: Maintain list; notify customers of changes.
• Dispute & correction: Provide correction workflow; re‑run enrichment after correction.


---

5. Trigger matrix (CSV)

trigger,condition,action,priority,notes
USDOT_provided,usdot present,Run FMCSA SAFER and MCMIS,High,Deterministic ID
is_carrier_true,is_carrier == true,Require operating authority doc and COI,High,Mandatory onboarding docs
fmCSA_out_of_service,FMCSA status OOS,Compliance review and block onboarding,Critical,Until resolved
insurance_missing,COI not uploaded,Reminder and block activation,High,Must provide COI
low_confidence,confidence < 50,Route to manual review,High,Prevent false matches
sos_name_conflict,SOS record name differs,Require user confirmation,Medium,Reduce errors
bankruptcy_found,Recent bankruptcy,Underwriting review,High,Risk assessment
coi_expiring,COI expires within 30 days,Renewal reminder and flag,High,Continuity
manual_override,Operator override,Log operator and reason,High,Audit trail


---

6. UI prototype (onboarding_dashboard.html)

<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DigCargo Onboarding Dashboard — Prototype</title>
<style>
  body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial;margin:0;background:#f6f8fb;color:#111827}
  .container{display:grid;grid-template-columns:360px 1fr 420px;gap:18px;padding:18px;max-width:1400px;margin:18px auto}
  .card{background:#fff;border-radius:10px;padding:16px;box-shadow:0 1px 2px rgba(16,24,40,0.04)}
  .section-title{font-weight:600;margin-bottom:10px;color:#0f172a}
  label{display:block;font-size:13px;margin-top:10px;color:#111827}
  input,select{width:100%;padding:8px 10px;border:1px solid #e6e9ef;border-radius:6px;margin-top:6px;font-size:14px}
  button{background:#0b5cff;color:#fff;border:0;padding:8px 12px;border-radius:8px;cursor:pointer}
  .small-btn{padding:6px 8px;font-size:13px}
  .candidate{border:1px solid #eef2ff;background:linear-gradient(180deg,rgba(11,92,255,0.06),transparent);padding:10px;border-radius:8px;margin-bottom:8px;display:flex;justify-content:space-between;align-items:center}
  .confidence-high{background:#e6ffef;color:#2aa876;padding:6px 8px;border-radius:8px;font-weight:600}
  .confidence-med{background:#fff7e6;color:#b45309;padding:6px 8px;border-radius:8px;font-weight:600}
  .confidence-low{background:#fff0f0;color:#d9534f;padding:6px 8px;border-radius:8px;font-weight:600}
  pre{background:#0f172a;color:#fff;padding:12px;border-radius:8px;overflow:auto;font-size:12px}
  .contract-preview{height:520px;overflow:auto;padding:12px;border:1px dashed #e6eef8;border-radius:8px;background:#fbfdff}
</style>
</head>
<body>
<header style="background:linear-gradient(90deg,#0b5cff 0%,#2b8cff 100%);color:#fff;padding:20px 28px">
  <h1 style="margin:0;font-size:20px">DigCargo Onboarding Dashboard — Prototype</h1>
  <p style="margin:4px 0 0;font-size:13px;opacity:.95">Demo: onboarding form → identity correlation → contract → SLA → compliance</p>
</header>

<div class="container">
  <div class="card">
    <div class="section-title">Onboarding Form</div>
    <label>Company / Applicant Name</label><input id="input_name" type="text" placeholder="Company or person">
    <label>USDOT / MC</label><input id="input_usdot" type="text" placeholder="USDOT or MC">
    <label>Primary Email</label><input id="input_email" type="email" placeholder="contact@example.com">
    <label>Primary Phone</label><input id="input_phone" type="text" placeholder="+1-555-555-5555">
    <label>Is Carrier?</label><select id="input_is_carrier"><option value="false">No</option><option value="true">Yes</option></select>
    <div style="margin-top:12px;display:flex;gap:8px">
      <button id="btn_enrich">Run Enrichment</button>
      <button id="btn_clear" class="small-btn" style="background:#f3f4f6;color:#111;border:1px solid #e6e9ef">Clear</button>
    </div>

    <hr style="margin:12px 0" />
    <div class="section-title">Type‑ahead Candidates</div>
    <div id="candidates_list" style="max-height:260px;overflow:auto"></div>
  </div>

  <div style="display:flex;flex-direction:column;gap:12px">
    <div class="card">
      <div class="section-title">Identity Correlation</div>
      <div id="candidate_cards"></div>
      <div class="section-title" style="margin-top:10px">Selected Candidate</div>
      <div id="selected_card" style="min-height:120px;padding:10px;border-radius:8px;border:1px solid #eef2ff;background:#fff"></div>
      <div style="margin-top:10px">
        <button id="btn_populate" class="small-btn">Populate Contract</button>
        <button id="btn_manual" class="small-btn" style="background:#fff;border:1px solid #e6e9ef;color:#111">Manual Review</button>
      </div>
    </div>

    <div class="card">
      <div class="section-title">Contract Preview</div>
      <div class="contract-preview" id="contract_preview"></div>
      <div style="margin-top:8px;display:flex;gap:8px;align-items:center">
        <button id="btn_download" class="small-btn">Export (simulate)</button>
        <div style="color:#6b7280;font-size:13px">Export triggers webhook to contract generator in production.</div>
      </div>
    </div>
  </div>

  <div style="display:flex;flex-direction:column;gap:12px">
    <div class="card">
      <div class="section-title">SLA Monitor</div>
      <label>Uptime Target</label>
      <select id="sla_select"><option value="98.0">98.0%</option><option value="99.0">99.0%</option><option value="99.5" selected>99.5%</option></select>
      <div style="margin-top:8px"><label>Measured Uptime (%)</label><input id="measured_uptime" type="number" step="0.01" value="99.2"></div>
      <button id="btn_calc_credit" class="small-btn" style="margin-top:8px">Calculate Credit</button>
      <div id="credit_result" style="margin-top:8px;color:#6b7280"></div>
    </div>

    <div class="card">
      <div class="section-title">Compliance & Audit</div>
      <div><strong>Consent Log</strong></div>
      <div id="consent_log" style="font-family:monospace;background:#fff;padding:8px;border-radius:6px;border:1px solid #eef2ff;font-size:12px;height:80px;overflow:auto">No consent recorded</div>
      <div style="margin-top:8px"><strong>Enrichment Audit (latest)</strong></div>
      <pre id="audit_json" style="height:160px;overflow:auto">{} </pre>
      <div style="margin-top:8px"><strong>Manual Review Queue</strong></div>
      <div id="manual_queue" style="color:#6b7280">No items</div>
    </div>
  </div>
</div>

<script>
const SAMPLE_DATA = {
  candidates: [
    { id:'CAND-001', legalName:'Onyx Global Inc', dba:'Onyx Global', usdot:'USDOT-123456', mc:'MC-654321', address:'1889 Camelback Dr, Sparks, NV 89434', phone:'+1-775-470-9919', source:'FMCSA', confidence:92, riskFlags:[] },
    { id:'CAND-002', legalName:'Onyx Logistics LLC', dba:'', usdot:'USDOT-999999', mc:'', address:'1200 Logistics Way, Reno, NV 89502', phone:'+1-775-000-0000', source:'SOS', confidence:64, riskFlags:['INSURANCE_EXPIRED'] }
  ],
  contractTemplate: `# MASTER SAAS SERVICES AGREEMENT

This Agreement is entered into as of {{EFFECTIVE_DATE}} between {{COMPANY_NAME}} and {{CUSTOMER_LEGAL_NAME}}.

**Services:** Access to DigCargo TMS. Trial: {{TRIAL_PERIOD_DAYS}} days. Fee: ${{MONTHLY_FEE_PER_USER}} per user/month.

**SLA Target:** {{SLA_TARGET}}.

**Signatures:**
Company: {{COMPANY_NAME}}
Customer: {{CUSTOMER_LEGAL_NAME}}
Authorized Signer: {{AUTHORIZED_SIGNER_NAME}} ({{AUTHORIZED_SIGNER_EMAIL}})
`
};
function populateTemplate(template, data){
  return template.replace(/\{\{([A-Z0-9_]+)\}\}/g,(m,k)=> (k in data)?data[k]:m);
}
const candidatesListEl=document.getElementById('candidates_list');
const candidateCardsEl=document.getElementById('candidate_cards');
const selectedCardEl=document.getElementById('selected_card');
const contractPreviewEl=document.getElementById('contract_preview');
const consentLog=document.getElementById('consent_log');
const auditJsonEl=document.getElementById('audit_json');
const manualQueueEl=document.getElementById('manual_queue');
let selectedCandidate=null, formState={}, lastEnrichment=null;

function renderConfidenceBadge(score){
  if(score>=80) return '<span class="confidence-high">High '+score+'%</span>';
  if(score>=50) return '<span class="confidence-med">Medium '+score+'%</span>';
  return '<span class="confidence-low">Low '+score+'%</span>';
}
function renderCandidates(cands){
  candidatesListEl.innerHTML=''; candidateCardsEl.innerHTML='';
  cands.forEach(c=>{
    const el=document.createElement('div'); el.className='candidate';
    el.innerHTML=`<div><div style="font-weight:700">${c.legalName}</div><div style="color:#6b7280;font-size:13px">${c.address}</div><div style="margin-top:6px;color:#6b7280">Source: ${c.source} • USDOT: ${c.usdot||'—'}</div></div>
    <div style="text-align:right"><div style="margin-bottom:6px">${renderConfidenceBadge(c.confidence)}</div><button class="small-btn" onclick="selectCandidate('${c.id}')">Select</button></div>`;
    candidatesListEl.appendChild(el);
    const card=document.createElement('div'); card.style.cssText='border:1px solid #eef2ff;padding:8px;border-radius:8px;margin-bottom:8px';
    card.innerHTML=`<div style="font-weight:700">${c.legalName}</div><div style="color:#6b7280">${c.address}</div><div style="margin-top:6px">${renderConfidenceBadge(c.confidence)}</div><div style="margin-top:8px"><button class="small-btn" onclick="selectCandidate('${c.id}')">Select</button></div>`;
    candidateCardsEl.appendChild(card);
  });
}
function selectCandidate(id){
  const c=SAMPLE_DATA.candidates.find(x=>x.id===id); selectedCandidate=c;
  selectedCardEl.innerHTML=`<div style="font-weight:700">${c.legalName}</div><div style="color:#6b7280">${c.address}</div><div style="margin-top:6px">USDOT: ${c.usdot||'—'} • Phone: ${c.phone||'—'}</div><div style="margin-top:8px">Confidence: ${c.confidence}%</div>`;
  lastEnrichment={enrichment_run_id:'ENR-'+Math.random().toString(36).slice(2,9),timestamp:new Date().toISOString(),input:formState,candidates:SAMPLE_DATA.candidates,final_match:c,confidence_score:c.confidence,risk_flags:c.riskFlags||[]};
  auditJsonEl.textContent=JSON.stringify(lastEnrichment,null,2);
}
document.getElementById('btn_enrich').addEventListener('click',async()=>{
  formState={company_name:document.getElementById('input_name').value.trim(),usdot:document.getElementById('input_usdot').value.trim(),email:document.getElementById('input_email').value.trim(),phone:document.getElementById('input_phone').value.trim(),is_carrier:document.getElementById('input_is_carrier').value==='true',consent:true};
  consentLog.textContent=`${new Date().toISOString()} — Consent recorded for ${formState.email||'anonymous'}\n`+(consentLog.textContent||'');
  renderCandidates(SAMPLE_DATA.candidates); const top=[...SAMPLE_DATA.candidates].sort((a,b)=>b.confidence-a.confidence)[0]; if(top) selectCandidate(top.id);
});
document.getElementById('btn_clear').addEventListener('click',()=>{
  ['input_name','input_usdot','input_email','input_phone'].forEach(id=>document.getElementById(id).value=''); document.getElementById('input_is_carrier').value='false';
  candidatesListEl.innerHTML=''; candidateCardsEl.innerHTML=''; selectedCardEl.innerHTML=''; contractPreviewEl.innerHTML=''; auditJsonEl.textContent='{}'; consentLog.textContent='No consent recorded'; manualQueueEl.textContent='No items'; formState={}; selectedCandidate=null; lastEnrichment=null;
});
document.getElementById('btn_populate').addEventListener('click',()=>{
  if(!selectedCandidate){alert('Select a candidate first');return;}
  const payload={EFFECTIVE_DATE:new Date().toISOString().slice(0,10),COMPANY_NAME:'Digital Cargo Management, Inc.',COMPANY_ADDRESS:'76 Bretton Way, Mandeville, LA 70471',CUSTOMER_LEGAL_NAME:selectedCandidate.legalName,TRIAL_PERIOD_DAYS:'30',INITIAL_SERVICE_TERM_MONTHS:'6',MONTHLY_FEE_PER_USER:'150.00',SLA_TARGET:document.getElementById('sla_select').value+'%',AUTHORIZED_SIGNER_NAME:formState.email||'Authorized Signer',AUTHORIZED_SIGNER_EMAIL:formState.email||'signer@example.com'};
  const populated=populateTemplate(SAMPLE_DATA.contractTemplate,payload).replace(/^# (.*$)/gim,'<h2>$1</h2>').replace(/\*\*(.*?)\*\*/g,'<strong>$1</strong>').replace(/\n/g,'<br/>');
  contractPreviewEl.innerHTML=populated; window.lastContractPayload=payload; auditJsonEl.textContent=JSON.stringify(lastEnrichment,null,2);
});
document.getElementById('btn_download').addEventListener('click',()=>{
  if(!window.lastContractPayload){alert('No contract payload to export. Populate contract first.');return;}
  alert('Simulated contract export: payload prepared.');
  manualQueueEl.textContent='1 item ready for signature';
});
document.getElementById('btn_calc_credit').addEventListener('click',()=>{
  const target=parseFloat(document.getElementById('sla_select').value), measured=parseFloat(document.getElementById('measured_uptime').value), shortfall=target-measured;
  const tier='Standard'; let credit=0;
  if(shortfall<=0) credit=0; else if(shortfall<=0.5) credit=2; else if(shortfall<=1.0) credit=5; else if(shortfall<=2.0) credit=10; else credit=25;
  document.getElementById('credit_result').textContent=`Calculated credit: ${credit}% of monthly fee. (Shortfall: ${shortfall.toFixed(2)}%)`;
});
renderCandidates(SAMPLE_DATA.candidates);
</script>
</body>
</html>


---

7. OpenAPI specification (openapi-enrichment-contracts.yaml)

openapi: 3.0.3
info:
  title: DigCargo Enrichment & Contract API
  version: "1.0.0"
  description: |
    API for onboarding enrichment, identity correlation, audit evidence, and contract generation.
servers:
  - url: https://api.digcargo.example/v1
    description: Production
  - url: https://staging-api.digcargo.example/v1
    description: Staging

components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: x-api-key
    OAuth2ClientCredentials:
      type: oauth2
      flows:
        clientCredentials:
          tokenUrl: https://auth.example/oauth2/token
          scopes:
            enrich: "Enrichment and lookup"
            contract: "Contract generation"
  schemas:
    EnrichmentRequest:
      type: object
      required: [submitter_email, submitter_ip, inputs]
      properties:
        submitter_email: { type: string, format: email }
        submitter_ip: { type: string }
        consent: { type: boolean }
        inputs:
          type: object
          properties:
            company_name: { type: string }
            dba: { type: string }
            usdot: { type: string }
            mc: { type: string }
            email: { type: string, format: email }
            phone: { type: string }
            address: { type: string }
            state: { type: string }
            is_carrier: { type: boolean }
            additional_fields: { type: object }
    Candidate:
      type: object
      required: [candidate_id, legal_name, confidence]
      properties:
        candidate_id: { type: string }
        legal_name: { type: string }
        dba: { type: string }
        usdot: { type: string }
        mc: { type: string }
        address: { type: string }
        phone: { type: string }
        email: { type: string }
        source: { type: string }
        confidence: { type: integer }
        risk_flags: { type: array, items: { type: string } }
        raw_links: { type: object }
    EnrichmentResponse:
      type: object
      required: [enrichment_run_id, candidates]
      properties:
        enrichment_run_id: { type: string }
        timestamp: { type: string, format: date-time }
        candidates: { type: array, items: { $ref: '#/components/schemas/Candidate' } }
        final_match: { $ref: '#/components/schemas/Candidate' }
        confidence_score: { type: integer }
        risk_flags: { type: array, items: { type: string } }
        raw_sources: { type: object }
    AuditRecord:
      type: object
      required: [enrichment_run_id, timestamp, input, candidates]
      properties:
        enrichment_run_id: { type: string }
        timestamp: { type: string, format: date-time }
        input: { $ref: '#/components/schemas/EnrichmentRequest' }
        candidates: { type: array, items: { $ref: '#/components/schemas/Candidate' } }
        final_match: { $ref: '#/components/schemas/Candidate' }
        confidence_score: { type: integer }
        risk_flags: { type: array, items: { type: string } }
        operator_override:
          type: object
          properties:
            operator_id: { type: string }
            reason: { type: string }
            timestamp: { type: string, format: date-time }
    ContractPayload:
      type: object
      required: [contract_id, placeholders]
      properties:
        contract_id: { type: string }
        placeholders:
          type: object
          additionalProperties: { type: string }
        audit_json_url: { type: string }
    ErrorModel:
      type: object
      properties:
        code: { type: string }
        message: { type: string }
        details: { type: object }
  parameters:
    usdotParam:
      name: usdot
      in: path
      required: true
      schema: { type: string }

paths:
  /enrich:
    post:
      summary: Enrich form submission and return candidate matches
      operationId: enrichSubmission
      security: [ { ApiKeyAuth: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/EnrichmentRequest' }
      responses:
        '200':
          description: Enrichment results
          content:
            application/json:
              schema: { $ref: '#/components/schemas/EnrichmentResponse' }
        '400':
          description: Bad request
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }
        '429':
          description: Rate limit exceeded
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /audit/{enrichment_run_id}:
    get:
      summary: Retrieve enrichment audit JSON
      operationId: getAudit
      security: [ { ApiKeyAuth: [] } ]
      parameters:
        - name: enrichment_run_id
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          description: Audit JSON
          content:
            application/json:
              schema: { $ref: '#/components/schemas/AuditRecord' }
        '404':
          description: Not found
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /lookup/fmcsa/{usdot}:
    get:
      summary: FMCSA SAFER snapshot lookup by USDOT
      operationId: lookupFmCSA
      security: [ { ApiKeyAuth: [] } ]
      parameters:
        - $ref: '#/components/parameters/usdotParam'
      responses:
        '200':
          description: FMCSA snapshot
          content:
            application/json:
              schema:
                type: object
                properties:
                  usdot: { type: string }
                  legal_name: { type: string }
                  dba: { type: string }
                  principal_address: { type: string }
                  status: { type: string }
                  basic_scores: { type: object }
                  raw_snapshot_url: { type: string }
        '404':
          description: Not found
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /lookup/sos/{state}/{entity_name}:
    get:
      summary: State SOS entity lookup
      operationId: lookupSOS
      security: [ { ApiKeyAuth: [] } ]
      parameters:
        - name: state
          in: path
          required: true
          schema: { type: string }
        - name: entity_name
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          description: SOS record
          content:
            application/json:
              schema:
                type: object
                properties:
                  sos_id: { type: string }
                  legal_name: { type: string }
                  status: { type: string }
                  registered_agent: { type: string }
                  filings:
                    type: array
                    items:
                      type: object
                      properties:
                        filing_type: { type: string }
                        filing_date: { type: string }
                        filing_url: { type: string }
        '404':
          description: Not found
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /lookup/phone:
    post:
      summary: Phone number lookup and history
      operationId: lookupPhone
      security: [ { ApiKeyAuth: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [phone]
              properties:
                phone: { type: string }
      responses:
        '200':
          description: Phone lookup result
          content:
            application/json:
              schema:
                type: object
                properties:
                  phone: { type: string }
                  carrier: { type: string }
                  line_type: { type: string }
                  owner: { type: string }
                  history:
                    type: array
                    items:
                      type: object
                      properties:
                        number: { type: string }
                        start_date: { type: string }
                        end_date: { type: string }
        '400':
          description: Bad request
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /insurance/verify:
    post:
      summary: Insurance certificate verification
      operationId: verifyInsurance
      security: [ { ApiKeyAuth: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [policy_number, insurer_name]
              properties:
                policy_number: { type: string }
                insurer_name: { type: string }
                effective_date: { type: string, format: date }
                expiry_date: { type: string, format: date }
      responses:
        '200':
          description: Verification result
          content:
            application/json:
              schema:
                type: object
                properties:
                  verified: { type: boolean }
                  limits:
                    type: object
                    properties:
                      auto_liability: { type: integer }
                      cargo: { type: integer }
                      general_liability: { type: integer }
                  raw_response_url: { type: string }
        '404':
          description: Policy not found
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }

  /contract/generate:
    post:
      summary: Generate contract payload and trigger e-signature
      operationId: generateContract
      security: [ { ApiKeyAuth: [] } ]
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/ContractPayload' }
      responses:
        '200':
          description: Contract generation accepted
          content:
            application/json:
              schema:
                type: object
                properties:
                  contract_id: { type: string }
                  status: { type: string }
                  signing_url: { type: string }
        '400':
          description: Validation error
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ErrorModel' }
        '500':
          description: Internal error


---

8. SDK (Node.js) and Postman collection

8.1 Node.js SDK (index.js)

const axios = require('axios');

class DigCargoClient {
  constructor({ baseUrl, apiKey }) {
    this.client = axios.create({
      baseURL: baseUrl || 'https://api.digcargo.example/v1',
      headers: { 'x-api-key': apiKey, 'Content-Type': 'application/json' },
      timeout: 20000
    });
  }
  async enrich(enrichmentRequest) { const { data } = await this.client.post('/enrich', enrichmentRequest); return data; }
  async getAudit(enrichmentRunId) { const { data } = await this.client.get(`/audit/${encodeURIComponent(enrichmentRunId)}`); return data; }
  async lookupFmCSA(usdot) { const { data } = await this.client.get(`/lookup/fmcsa/${encodeURIComponent(usdot)}`); return data; }
  async lookupSOS(state, entityName) { const { data } = await this.client.get(`/lookup/sos/${encodeURIComponent(state)}/${encodeURIComponent(entityName)}`); return data; }
  async lookupPhone(phone) { const { data } = await this.client.post('/lookup/phone', { phone }); return data; }
  async verifyInsurance(payload) { const { data } = await this.client.post('/insurance/verify', payload); return data; }
  async generateContract(contractPayload) { const { data } = await this.client.post('/contract/generate', contractPayload); return data; }
}

module.exports = DigCargoClient;


8.2 Postman collection (DigCargo_Enrichment_Contract.postman_collection.json)

{
  "info": {
    "name": "DigCargo Enrichment & Contract API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Enrich",
      "request": {
        "method": "POST",
        "header": [
          { "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" },
          { "key": "Content-Type", "value": "application/json", "type": "text" }
        ],
        "url": { "raw": "{{BASE_URL}}/enrich", "host": ["{{BASE_URL}}"], "path": ["enrich"] },
        "body": {
          "mode": "raw",
          "raw": "{\n  \"submitter_email\": \"ops@acme.example\",\n  \"submitter_ip\": \"203.0.113.45\",\n  \"consent\": true,\n  \"inputs\": {\n    \"company_name\": \"Acme Transport LLC\",\n    \"usdot\": \"1234567\",\n    \"email\": \"ops@acme.example\",\n    \"phone\": \"+15551234567\",\n    \"address\": \"123 Main St, Sacramento, CA 95814\",\n    \"state\": \"CA\",\n    \"is_carrier\": true\n  }\n}"
        }
      }
    },
    {
      "name": "Get Audit",
      "request": {
        "method": "GET",
        "header": [{ "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" }],
        "url": { "raw": "{{BASE_URL}}/audit/{{ENRICHMENT_RUN_ID}}", "host": ["{{BASE_URL}}"], "path": ["audit", "{{ENRICHMENT_RUN_ID}}"] }
      }
    },
    {
      "name": "Lookup FMCSA",
      "request": {
        "method": "GET",
        "header": [{ "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" }],
        "url": { "raw": "{{BASE_URL}}/lookup/fmcsa/{{USDOT}}", "host": ["{{BASE_URL}}"], "path": ["lookup", "fmcsa", "{{USDOT}}"] }
      }
    },
    {
      "name": "Lookup SOS",
      "request": {
        "method": "GET",
        "header": [{ "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" }],
        "url": { "raw": "{{BASE_URL}}/lookup/sos/{{STATE}}/{{ENTITY_NAME}}", "host": ["{{BASE_URL}}"], "path": ["lookup", "sos", "{{STATE}}", "{{ENTITY_NAME}}"] }
      }
    },
    {
      "name": "Lookup Phone",
      "request": {
        "method": "POST",
        "header": [
          { "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" },
          { "key": "Content-Type", "value": "application/json", "type": "text" }
        ],
        "url": { "raw": "{{BASE_URL}}/lookup/phone", "host": ["{{BASE_URL}}"], "path": ["lookup", "phone"] },
        "body": { "mode": "raw", "raw": "{ \"phone\": \"+15551234567\" }" }
      }
    },
    {
      "name": "Verify Insurance",
      "request": {
        "method": "POST",
        "header": [
          { "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" },
          { "key": "Content-Type", "value": "application/json", "type": "text" }
        ],
        "url": { "raw": "{{BASE_URL}}/insurance/verify", "host": ["{{BASE_URL}}"], "path": ["insurance", "verify"] },
        "body": {
          "mode": "raw",
          "raw": "{ \"policy_number\": \"POL-12345\", \"insurer_name\": \"Example Insurer\", \"effective_date\": \"2025-01-01\", \"expiry_date\": \"2026-01-01\" }"
        }
      }
    },
    {
      "name": "Generate Contract",
      "request": {
        "method": "POST",
        "header": [
          { "key": "x-api-key", "value": "{{API_KEY}}", "type": "text" },
          { "key": "Content-Type", "value": "application/json", "type": "text" }
        ],
        "url": { "raw": "{{BASE_URL}}/contract/generate", "host": ["{{BASE_URL}}"], "path": ["contract", "generate"] },
        "body": {
          "mode": "raw",
          "raw": "{\n  \"contract_id\": \"ctr-abc123\",\n  \"placeholders\": {\n    \"EFFECTIVE_DATE\": \"2026-01-15\",\n    \"COMPANY_NAME\": \"Digital Cargo Management, Inc.\",\n    \"CUSTOMER_LEGAL_NAME\": \"Acme Transport LLC\",\n    \"MONTHLY_FEE_PER_USER\": \"150.00\"\n  },\n  \"audit_json_url\": \"https://evidence.example/audit/enr-9a8b7c.json\"\n}"
        }
      }
    }
  ],
  "variable": [
    { "key": "BASE_URL", "value": "https://staging-api.digcargo.example/v1" },
    { "key": "API_KEY", "value": "replace-with-api-key" },
    { "key": "ENRICHMENT_RUN_ID", "value": "enr-demo-id" },
    { "key": "USDOT", "value": "1234567" },
    { "key": "STATE", "value": "CA" },
    { "key": "ENTITY_NAME", "value": "Acme Transport LLC" }
  ]
}


---

9. Server stub (Express)

/**
 * server.js — DigCargo Enrichment & Contract API (developer stub)
 * npm install express body-parser node-cache axios uuid
 */

const express = require('express');
const bodyParser = require('body-parser');
const NodeCache = require('node-cache');
const axios = require('axios');
const { v4: uuidv4 } = require('uuid');

const app = express();
app.use(bodyParser.json());

// Simple API key middleware
const API_KEY = process.env.API_KEY || 'dev-api-key';
app.use((req, res, next) => {
  const key = req.header('x-api-key');
  if (!key || key !== API_KEY) return res.status(401).json({ code: 'unauthorized', message: 'Invalid API key' });
  next();
});

const cache = new NodeCache({ stdTTL: 3600 }); // 1 hour

// Connector stubs
async function fetchFmCSA(usdot) {
  if (!usdot) return null;
  return {
    usdot,
    legal_name: 'Demo Carrier LLC',
    dba: 'Demo Carrier',
    principal_address: '123 Demo St, Sacramento, CA 95814',
    status: 'ACTIVE',
    basic_scores: { unsafe: 20 },
    raw_snapshot_url: `https://evidence.example/fmcsasnap-${usdot}.pdf`
  };
}
async function fetchSOS(state, entityName) {
  if (!state || !entityName) return null;
  return { sos_id: 'SOS-12345', legal_name: entityName, status: 'ACTIVE', registered_agent: 'Agent Name', filings: [] };
}
async function lookupPhone(phone) {
  if (!phone) return null;
  return { phone, carrier: 'DemoTel', line_type: 'mobile', owner: 'Demo Owner', history: [{ number: phone, start_date: '2019-01-01', end_date: null }] };
}
async function verifyInsurance(policyNumber, insurer) {
  if (!policyNumber || !insurer) return { verified: false };
  return { verified: true, limits: { auto_liability: 1000000, cargo: 100000, general_liability: 1000000 }, raw_response_url: `https://evidence.example/insurance-${policyNumber}.pdf` };
}

function normalizeName(name) { return (name || '').trim().toLowerCase().replace(/[^\w\s]/g, '').replace(/\s+/g, ' '); }
function computeScore(match) {
  let s = 0;
  if (match.usdot) s += 50;
  if (match.sos_id) s += 50;
  if (match.nameExact) s += 30;
  if (match.addressMatch) s += 25;
  if (match.phoneMatch) s += 20;
  if (match.emailDomainMatch) s += 15;
  if (match.negativeFlags && match.negativeFlags.length) s -= 40;
  return Math.max(0, Math.min(100, s));
}

const auditStore = new Map();

app.post('/v1/enrich', async (req, res) => {
  try {
    const body = req.body;
    if (!body || !body.inputs || !body.submitter_email || !body.submitter_ip) {
      return res.status(400).json({ code: 'invalid_request', message: 'Missing required fields' });
    }
    if (!body.consent) {
      return res.status(400).json({ code: 'consent_required', message: 'Consent required for enrichment' });
    }
    const inputs = body.inputs;
    const runId = 'enr-' + uuidv4();
    const timestamp = new Date().toISOString();

    const [fmcs, sos, phone] = await Promise.all([
      inputs.usdot ? fetchFmCSA(inputs.usdot) : null,
      (inputs.state && inputs.company_name) ? fetchSOS(inputs.state, inputs.company_name) : null,
      inputs.phone ? lookupPhone(inputs.phone) : null
    ]);

    const candidates = [];
    if (fmcs) {
      const c = {
        candidate_id: 'cnd-' + uuidv4(),
        legal_name: fmcs.legal_name,
        dba: fmcs.dba,
        usdot: fmcs.usdot || inputs.usdot,
        mc: fmcs.mc || null,
        address: fmcs.principal_address,
        phone: inputs.phone || (phone && phone.phone) || null,
        email: inputs.email || null,
        source: 'FMCSA',
        raw_links: { fmCSA_snapshot: fmcs.raw_snapshot_url },
        risk_flags: []
      };
      candidates.push(c);
    }
    if (sos) {
      const c = {
        candidate_id: 'cnd-' + uuidv4(),
        legal_name: sos.legal_name,
        dba: null,
        usdot: null,
        mc: null,
        address: null,
        phone: inputs.phone || null,
        email: inputs.email || null,
        source: 'SOS',
        raw_links: { sos_filing: `https://evidence.example/sos-${sos.sos_id}.pdf` },
        risk_flags: []
      };
      candidates.push(c);
    }
    const webCandidate = {
      candidate_id: 'cnd-' + uuidv4(),
      legal_name: inputs.company_name || inputs.email,
      dba: inputs.dba || null,
      usdot: inputs.usdot || null,
      mc: inputs.mc || null,
      address: inputs.address || null,
      phone: inputs.phone || null,
      email: inputs.email || null,
      source: 'WEB',
      raw_links: {},
      risk_flags: []
    };
    candidates.push(webCandidate);

    const normalizedInputName = normalizeName(inputs.company_name || '');
    for (const c of candidates) {
      const normalizedCandidateName = normalizeName(c.legal_name || '');
      const match = {
        usdot: !!c.usdot,
        sos_id: !!(c.raw_links && c.raw_links.sos_filing),
        nameExact: normalizedCandidateName && normalizedInputName && normalizedCandidateName === normalizedInputName,
        addressMatch: c.address && inputs.address && c.address.toLowerCase().includes((inputs.address || '').toLowerCase()),
        phoneMatch: c.phone && inputs.phone && c.phone === inputs.phone,
        emailDomainMatch: c.email && inputs.email && c.email.split('@')[1] === inputs.email.split('@')[1],
        negativeFlags: c.risk_flags || []
      };
      c.confidence = computeScore(match);
    }

    candidates.sort((a, b) => b.confidence - a.confidence);
    const finalMatch = candidates[0] || null;
    const confidenceScore = finalMatch ? finalMatch.confidence : 0;

    const auditRecord = {
      enrichment_run_id: runId,
      timestamp,
      input: body,
      candidates,
      final_match: finalMatch,
      confidence_score: confidenceScore,
      risk_flags: finalMatch ? finalMatch.risk_flags : []
    };
    auditStore.set(runId, auditRecord);

    const auditUrl = `https://evidence.example/audit/${runId}.json`; // placeholder
    return res.json({
      enrichment_run_id: runId,
      timestamp,
      candidates,
      final_match: finalMatch,
      confidence_score: confidenceScore,
      risk_flags: finalMatch ? finalMatch.risk_flags : [],
      raw_sources: { fmCSA: fmcs || null, sos: sos || null, phone: phone || null },
      audit_url: auditUrl
    });

  } catch (err) {
    console.error('Enrichment error', err);
    return res.status(500).json({ code: 'internal_error', message: 'Enrichment failed', details: err.toString() });
  }
});

app.get('/v1/audit/:id', (req, res) => {
  const id = req.params.id;
  if (!auditStore.has(id)) return res.status(404).json({ code: 'not_found', message: 'Audit record not found' });
  return res.json(auditStore.get(id));
});

app.post('/v1/contract/generate', async (req, res) => {
  try {
    const payload = req.body;
    if (!payload || !payload.placeholders) return res.status(400).json({ code: 'invalid_payload', message: 'Missing placeholders' });
    if (!payload.placeholders.CUSTOMER_LEGAL_NAME) return res.status(400).json({ code: 'missing_placeholder', message: 'CUSTOMER_LEGAL_NAME required' });

    const contractId = 'ctr-' + uuidv4();
    const renderedUrl = `https://evidence.example/contracts/${contractId}.pdf`;
    const signingUrl = `https://esign.example/sign/${contractId}`;
    return res.json({ contract_id: contractId, status: 'created', signing_url: signingUrl, rendered_url: renderedUrl });

  } catch (err) {
    console.error('Contract generation error', err);
    return res.status(500).json({ code: 'internal_error', message: 'Contract generation failed' });
  }
});

app.get('/v1/health', (req, res) => res.json({ status: 'ok', timestamp: new Date().toISOString() }));
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`DigCargo Enrichment API stub listening on ${PORT}`));


---

10. Sample submissions and unit tests

10.1 sample_submissions.csv

company_legal_name,customer_legal_name,usdot,email,phone,address,state,is_carrier,insurance_certificate_url
Acme Transport LLC,Acme Transport LLC,1234567,ops@acme.example,+15551234567,"123 Main St, Sacramento, CA 95814",CA,true,https://evidence.example/coi-acme.pdf
Beta Logistics Inc,Beta Logistics Inc,,contact@beta.example,+15559876543,"456 Oak St, San Jose, CA 95112",CA,false,
Gamma Freight LLC,Gamma Freight LLC,9876543,gamma@freight.example,+15557654321,"789 Pine St, Los Angeles, CA 90001",CA,true,https://evidence.example/coi-gamma.pdf


10.2 test_webhook_payloads.json

[
  {
    "contract_id": "ctr-001",
    "placeholders": {
      "EFFECTIVE_DATE": "2025-12-09",
      "COMPANY_NAME": "Digital Cargo Management, Inc.",
      "CUSTOMER_LEGAL_NAME": "Acme Transport LLC",
      "MONTHLY_FEE_PER_USER": "150.00",
      "SLA_TARGET": "99.5%"
    },
    "audit_json_url": "https://evidence.example/audit/enr-001.json"
  },
  {
    "contract_id": "ctr-002",
    "placeholders": {
      "EFFECTIVE_DATE": "2025-12-09",
      "COMPANY_NAME": "Digital Cargo Management, Inc.",
      "CUSTOMER_LEGAL_NAME": "Beta Logistics Inc",
      "MONTHLY_FEE_PER_USER": "120.00",
      "SLA_TARGET": "99.0%"
    },
    "audit_json_url": "https://evidence.example/audit/enr-002.json"
  }
]


10.3 apps_script_tests.gs

function testValidateFormData() {
  const sample = {
    'Company Legal Name': 'Acme Transport LLC',
    'Company Contact Email': 'ops@acme.example',
    'Customer Legal Name': 'Acme Transport LLC',
    'Customer Primary Contact Email': 'contact@acme.example'
  };
  const result = validateFormData(sample);
  Logger.log(JSON.stringify(result));
}

function testNormalizeFormData() {
  const sample = { 'Company Legal Name': '  Acme Transport LLC  ' };
  const normalized = normalizeFormData(sample);
  Logger.log(normalized['Company Legal Name']); // "Acme Transport LLC"
}

function testComputeConfidenceScore() {
  const sample = { 'USDOT': '1234567', 'Customer Legal Name': 'Acme Transport LLC', 'Customer Address': '123 Main St' };
  const score = computeConfidenceScore(sample);
  Logger.log(score); // Expect >=80
}


---

11. Artifacts (evidence and audit stubs)

11.1 artifacts/evidence_samples/README.md

# Evidence Samples
- fmCSA_snapshot_example.pdf — Example FMCSA SAFER snapshot.
- sos_filing_example.pdf — Example Secretary of State filing.
- insurance_coi_example.pdf — Example Certificate of Insurance.

Store production evidence in secure object storage (S3/GCS) with signed URLs. Reference those URLs in `raw_links` (OpenAPI) and in the contract payload as needed.


11.2 artifacts/audit_json_examples/README.md

# Audit JSON Examples
- enr-example.json — Sample enrichment audit JSON record for testing.

Use audit JSON to support manual review, evidence attachments, and compliance logging. Retain for 7 years per retention policy.


---

12. Legal review documents

12.1 legal_review/DPA_checklist.md

# DPA Checklist
- Roles: Controller (Customer), Processor (Company).
- Subprocessors: Maintain list; notify material changes; equivalent protections.
- Breach Notification: Without undue delay with available details and remediation steps.
- Data Subject Rights: Assist with access, correction, deletion requests.
- Jurisdiction: CPRA/CCPA alignment; no sale of Personal Data.
- Security: Encryption in transit/at rest; RBAC; logging; monitoring; backups.
- Return/Deletion: Within DATA_RETURN_DAYS unless lawful retention applies.


12.2 legal_review/insurance_limits_recommendation.md

# Insurance Limits Recommendation
- Auto Liability: $1,000,000 per occurrence
- Cargo: $100,000 per occurrence
- General Liability: $1,000,000 per occurrence
- Workers’ Compensation: statutory
- Umbrella/Excess: $2,000,000 recommended

Rationale: standard carrier risk coverage; aligns with common market expectations and contractual limits.


12.3 legal_review/retention_policy.md

# Retention Policy
- Raw enrichment payloads: 13 months
- Normalized profiles: 5 years
- Audit logs: 7 years
- Operational logs: 90 days

Ensure secure deletion workflows and audit trails for retention and disposal.


---

13. Operations and monitoring (specs and runbooks)

13.1 ops/monitoring_spec.md

# Monitoring Specification
- Synthetic Checks: every 1 minute from 3+ regions.
- Uptime Targets: 98.0%, 99.0%, 99.5% per SLA tier.
- Prometheus Example:
  avg_over_time(up{job="digcargo-api"}[5m]) < 0.99
- Datadog Monitor (YAML):
  monitor:
    type: metric alert
    query: "avg(last_5m):avg:digcargo.api.uptime < 0.99"
    message: "SLA breach detected — notify SRE and Customer Success"
- Alerting: PagerDuty escalation for critical incidents; email/slack for non-critical.
- SLA Credits: Automate calculation per Exhibit 3 thresholds monthly.


13.2 ops/logging_and_retention.md

# Logging & Retention
- Structured JSON logs with request IDs and user context.
- Encryption at rest; TLS in transit.
- RBAC: restrict access to PII; audit log access.
- Retention: 90 days for operational logs; export monthly summaries for compliance if needed.


13.3 ops/incident_runbooks/README.md

# Incident Runbooks

## DB Failover
- Detect primary failure; promote replica; update DNS/service discovery.
- Validate replication consistency; run smoke tests; communicate status.

## Auth Service Outage
- Switch to backup IdP if configured; degrade gracefully; inform users.
- Monitor login success rate; restore primary; document incident postmortem.

## Third-Party API Outage
- Circuit breaker engaged; retries with exponential backoff; cache last-known good responses if permissible.
- Notify compliance if regulatory data unavailable; resume enrichment when service recovers.


---

14. Design specifications

14.1 design/typeahead_ui_spec.md

# Type-ahead UI Spec
- Trigger: 3+ characters typed OR USDOT entered.
- Candidate Card: legal name, USDOT/MC (if present), address, source, confidence badge, evidence links.
- Confidence Badges: green (≥80), orange (50–79), red (<50).
- Evidence Links: open in new tab; show snapshot URL.
- Keyboard Navigation: up/down to select; enter to confirm; escape to cancel.
- Populate Contract: single click; shows contract preview with placeholders replaced.


14.2 design/runbooks.md

# Manual Review & Compliance Runbooks
- Manual Review: operator selects candidate; logs reason and evidence; assigns confidence override.
- Compliance Escalation: risk flags (out-of-service, expired insurance, bankruptcy) route to compliance; block onboarding until cleared.
- Audit Logging: record operator ID, action, timestamp, evidence references; maintain history for 7 years.


---

15. Sprint plan (milestones)

# Sprint Plan

## Week 1
- Import mapping.csv; deploy Apps Script (initializer + merge script).
- Set CONTRACT_WEBHOOK_URL; run webhook smoke tests.

## Week 2
- Implement FMCSA/SOS connectors; persist raw snapshots to secure storage.
- Provide audit URL in enrichment responses.

## Week 3
- Integrate type-ahead UI with enrichment API; candidate cards and evidence links.

## Week 4
- Manual review dashboard; consent capture and logging; audit store integration.

## Week 5
- SLA monitoring and synthetic checks; monthly credit automation.

## Week 6
- Legal sign-off; security review and penetration testing; production rollout.


---

16. Cover sheet and sign-off agenda

16.1 Cover sheet

# Cover Sheet — DigCargo TMS Onboarding & Enrichment Automation
Version: v1.0
Jurisdiction: California; Sacramento County
Artifacts: Contract package, mapping, Apps Script, OpenAPI, SDK, Postman, server stub, UI prototype, enrichment spec, trigger matrix, sample submissions, unit tests, artifacts stubs, legal review docs, ops specs, design specs, sprint plan, quickstart, directory tree.

Attendees:
- Product Owner
- Backend Engineering Lead
- Frontend Engineering Lead
- DevOps / SRE
- Security / Privacy Officer
- Legal Counsel (California)
- Compliance / Risk
- Operations / Support
- Sponsor

Sign-off Checklist:
- Legal review (DPA) approved
- Insurance limits confirmed
- FMCSA/SOS connectors tested
- Phone/COI verification in place
- Consent capture implemented
- Audit JSON stored securely
- Contract generator + e-sign integrated
- SLA monitoring live; credit automation configured
- Manual review dashboard deployed; RBAC enforced
- Security review completed


16.2 Agenda (90 minutes)

# Sign-off Agenda (90 min)
1. Objectives (5 min)
2. Executive overview (10 min)
3. Technical architecture & enrichment (20 min)
4. API walkthrough (15 min)
5. Demo (UI prototype) (15 min)
6. Ops monitoring & SLA credits (10 min)
7. Legal/compliance review (10 min)
8. Timeline & rollout (5 min)
9. Q&A (10 min)


---

17. Quickstart (mintLee format)

# Quickstart — DigCargo Onboarding Automation (mintLee)

## Setup
- Clone repo `/digcargo_onboarding_package_v1.0/`.
- Google Sheets: import `mapping.csv`; run `initializer.gs`; add `onboard_merge.gs`; set `CONTRACT_WEBHOOK_URL`.
- API: deploy `server.js` (npm install; node server.js).
- Postman: import collection; set `BASE_URL` and `API_KEY`.

## Enrichment
- POST `/enrich` with consented form payload.
- GET `/audit/{id}` for audit JSON; attach URL to contract payload.
- Evidence: store FMCSA/SOS/COI snapshots in secure storage; reference in `raw_links`.

## Contract Generation
- Build placeholders; POST `/contract/generate`.
- Use returned `signing_url` for e‑signature.

## Monitoring
- SLA targets: 98.0%, 99.0%, 99.5%.
- Synthetic checks: 1‑minute interval from 3+ regions.
- Monthly credit automation per Exhibit 3.

## Compliance
- Consent required; store timestamp and IP.
- Retention: raw 13m; normalized 5y; audit logs 7y; logs 90d.
- Security: TLS; encryption at rest; RBAC; subprocessors notifications.

## Next Steps
- Replace stubs with production connectors.
- Integrate e‑signature provider and run end‑to‑end tests.
- Finalize legal sign‑off; schedule production rollout.


---

18. Directory tree (GitHub → Mintly)

/digcargo_onboarding_package_v1.0/
├─ README.md
├─ DIGCARGO_SAAS_PACKAGE.md
├─ openapi-enrichment-contracts.yaml
├─ mapping.csv
├─ google_sheets_initializer/
│  └─ initializer.gs
├─ apps_script/
│  └─ onboard_merge.gs
├─ sdk/
│  └─ index.js
├─ postman/
│  └─ DigCargo_Enrichment_Contract.postman_collection.json
├─ server_stub/
│  └─ server.js
├─ enrichment_spec.md
├─ trigger_matrix.csv
├─ onboarding_dashboard.html
├─ sample_submissions.csv
├─ unit_tests/
│  ├─ test_webhook_payloads.json
│  └─ apps_script_tests.gs
├─ artifacts/
│  ├─ evidence_samples/
│  │  └─ README.md
│  └─ audit_json_examples/
│     └─ README.md
├─ legal_review/
│  ├─ DPA_checklist.md
│  ├─ insurance_limits_recommendation.md
│  └─ retention_policy.md
├─ ops/
│  ├─ monitoring_spec.md
│  ├─ logging_and_retention.md
│  └─ incident_runbooks/
│     └─ README.md
├─ design/
│  ├─ typeahead_ui_spec.md
│  └─ runbooks.md
└─ sprint_plan.md


---

This is a single, unified Markdown output containing all required artifacts, code, specs, tables, and guides. It is comprehensive, GitHub‑ready, and designed for Mintly synchronization and stakeholder distribution.
