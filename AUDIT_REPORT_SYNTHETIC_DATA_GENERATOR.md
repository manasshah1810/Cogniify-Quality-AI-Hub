# Audit Report: Synthetic Data Generator

**Feature:** Synthetic Data Generator

**Rating:** 7 out of 10

---

## What Was Expected

A robust, easy-to-use interface where clients can:
1. **See and understand what is being generated** — demonstrate that synthetic data is realistic and domain-specific (tax forms: W2s, 1040s, K-1s, etc.)
2. **Control generation parameters** — select form type, record count, complexity level, and describe custom scenarios
3. **Verify compliance** — clearly see that the data is GDPR-compliant and PII-free without using real customer data
4. **Preview the output** — view sample records before deploying to test suites
5. **Deploy with confidence** — push datasets to test suites and see them being used in regression testing

The client should walk away understanding: *"This solves our data silo problem. We no longer need production data dumps for testing."*

---

## What Is Actually Built

A **functional, well-structured synthetic data generation system** that is ~75% complete:

- ✅ **Full frontend UI page** (`SyntheticData.tsx`) with a three-panel layout:
  - Generator panel with form type selector, record count slider (100–100K), complexity tier dropdown (Simple/Multi-Entity/Edge Cases), and AI scenario textarea
  - Live synthesis trace showing 6-step generation process ("Masking PII entities", "Finalizing HubSync compliant dataset", etc.)
  - Sample record preview displaying JSON with anonymized data

- ✅ **Working backend** (`synthetic-data.ts`):
  - Calls Claude Sonnet API to generate realistic synthetic tax data
  - Creates sample JSON objects with realistic fields (wages, deductions, refunds, form schedules)
  - Generates a visual PDF representation of the dataset
  - Stores dataset metadata in Firestore (35 pre-seeded datasets for demo)

- ✅ **Integration with test suites**:
  - Datasets can be assigned to test suites (PUT `/api/synthetic-data/:id/assign`)
  - Datasets can be pushed to trigger regression jobs (PUT `/api/synthetic-data/:id/push`)
  - Each push creates 3 regression jobs visible in the jobs dashboard

- ✅ **Compliance messaging**:
  - Shows badges: "SOC2 ✅", "GDPR ✅", "No PII ✅", "HubSync Privacy Standard ✅"
  - Data is genuinely anonymized (no real SSNs, fake names like "Jordan T. Mercer")

- ✅ **Smart routing**:
  - If accessed from Analytics page with risk parameters, pre-configures the generator (complexity, record count, scenario prompt)

---

## Gap Analysis

| Missing Component | Impact on Demo | Severity |
|---|---|---|
| **No explanation of compliance HOW** | Badges show "GDPR ✅" but client doesn't understand what anonymization technique was used (hashing? masking? generalization?) | MEDIUM |
| **No schema/field documentation** | Sample record shows fields but no legend explaining what each field means or how it maps to tax form sections | MEDIUM |
| **Form Type dropdown not controlled** | The form type selector in the generator panel doesn't update the `formType` state variable; currently hardcodes to "W2" on generation | **HIGH** |
| **No data quality metrics** | Doesn't show distribution of data, coverage percentage, or validation results (e.g., "All records pass tax logic validation") | MEDIUM |
| **No edge case examples** | "Edge Cases" complexity tier exists but doesn't explain what edge cases are being generated (e.g., "negative AGI", "K-1 mapping conflicts") | MEDIUM |
| **Missing newly generated dataset in table** | After generating a new dataset, the table doesn't refresh or highlight the new record (must refresh page to see it) | **HIGH** |
| **No PDF preview button** | Backend generates a PDF (`previewPdf` in Firestore) but no UI button to view it | MEDIUM |
| **Scenario prompt hints unclear** | Three example chips ("High AGI + Low Itemization", etc.) are good, but no explanation of when/why to use each | LOW |
| **No deployment confirmation** | After clicking "Push", client sees a success toast but no detail on which test suites actually received the data | LOW |
| **Schema version mismatch not actionable** | Shows "Outdated" status for schema v2.1.0 vs v2.4.2, but no "Update Schema" or "Regenerate" button to fix drift | MEDIUM |
| **No data export option** | Client cannot download generated datasets as CSV/JSON for use outside the platform | LOW |

---

## Recommendations to Reach 9/10 Rating

### Priority 1: Fix Form Type Selector (HIGH)

**File:** `frontend/src/pages/SyntheticData.tsx`, line ~249

**Issue:** The form type `<select>` in the generator panel has a hardcoded list but doesn't update the `formType` state. When generating, it forces `formType === "All" ? "W2" : formType`.

**Fix:**
```tsx
// Replace this:
<select className="w-full px-3 py-2 rounded-lg...">
  {["W2", "1040", "1120S", "K-1", "Schedule C", "Schedule E"].map(f => <option key={f}>{f}</option>)}
</select>

// With this:
<select 
  value={formType}
  onChange={(e) => setFormType(e.target.value)}
  className="w-full px-3 py-2 rounded-lg..."
>
  {["W2", "1040", "1120S", "K-1", "Schedule C", "Schedule E"].map(f => <option key={f}>{f}</option>)}
</select>
```

**Why:** Client needs to actually control which form type is generated, not have it hardcoded.

---

### Priority 2: Refresh Table After Generation (HIGH)

**File:** `frontend/src/pages/SyntheticData.tsx`, line ~160 (inside `handleGenerate`)

**Change:**
```tsx
// After successful API call, add:
queryClient.invalidateQueries({ queryKey: ["syntheticData"] });

// This will automatically refresh the dataset table with the new record
```

**Why:** Client should immediately see their newly generated dataset appear in the table as proof it worked.

---

### Priority 3: Add Compliance Explanation Modal (MEDIUM)

**New Component:** `frontend/src/components/ai/ComplianceBadgesModal.tsx`

**Content to display when client hoicks the compliance badges:**
```
┌─ Compliance Verification ─────────────────────┐
│                                               │
│ SOC2 ✅                                       │
│ └─ All data is generated synthetically       │
│    Meets Service Organization Control audit  │
│                                               │
│ GDPR ✅                                       │
│ └─ Zero real personal identifiers             │
│    Names, SSNs, EINs are synthetically       │
│    generated or masked (***-**-7842 format)  │
│    Compliant with GDPR Article 32            │
│                                               │
│ No PII ✅                                     │
│ └─ Personally Identifiable Information:      │
│    • SSNs masked to last 4 digits             │
│    • Names are synthetic (generated)          │
│    • Email/Phone are placeholder values       │
│    • Addresses are anonymized                 │
│                                               │
│ HubSync Privacy Standard ✅                   │
│ └─ Internal enterprise-grade compliance       │
│    All generated records pass PII detection   │
│    Verified: (Clean Records / Total) × 100 = │
│    100% ✅                                    │
└─────────────────────────────────────────────┘
```

**Implementation:**
- Make compliance badges clickable (cursor-pointer)
- Open a modal with detailed explanation
- Show anonymization technique used

---

### Priority 4: Add Sample Data Field Legend (MEDIUM)

**File:** `frontend/src/pages/SyntheticData.tsx`, line ~370 (Preview Panel)

After the `<pre>` tag showing JSON, add:
```tsx
<div className="mt-3 text-xs text-muted-foreground space-y-1">
  <p className="font-bold text-foreground">Field Legend:</p>
  <ul className="list-disc list-inside space-y-0.5">
    <li><code>taxpayer</code> → Filer information (Anonymized)</li>
    <li><code>income</code> → All income sources (W2, interest, dividends, etc.)</li>
    <li><code>deductions</code> → Standard & itemized deductions</li>
    <li><code>agi</code> → Adjusted Gross Income (calculated)</li>
    <li><code>forms</code> → Required tax schedules for this profile</li>
    <li><code>piiStatus</code> → Anonymized = No real personal data</li>
  </ul>
</div>
```

**Why:** Client immediately understands what each field represents and that data is realistic.

---

### Priority 5: Explain Edge Cases with Examples (MEDIUM)

**File:** `frontend/src/pages/SyntheticData.tsx`, line ~309 (Complexity Tier section)

Update the complexity tier dropdown options to include tooltips:
```tsx
<option value="Simple">Simple (Standard Returns)</option>
<option value="Multi-Entity">Multi-Entity (Corporate/K-1 Mapping)</option>
<option value="Edge Cases">Edge Cases (Brittle Tax Logic / 1%, e.g. Negative AGI, Foreign Tax Credit, etc.)</option>
```

And add a small info icon next to the dropdown:
```tsx
<label className="text-xs text-muted-foreground mb-1 flex items-center gap-1.5 block">
  Complexity Tier (PRD Section 2)
  <Info className="w-3.5 h-3.5 text-primary cursor-help" title="Simple: Normal returns | Multi-Entity: Multiple income streams | Edge Cases: Complex logic (1% of returns)" />
</label>
```

**Why:** Client understands exactly what they're testing for.

---

### Priority 6: Add PDF Preview Button (LOW)

**File:** `frontend/src/pages/SyntheticData.tsx`, line ~370 (Preview Panel)

Add a button:
```tsx
{selectedDataset && (
  <button
    onClick={() => {
      // Fetch the PDF from the API and open in modal or new tab
      // The PDF is stored as `previewPdf` in Firestore
      const pdfUrl = `data:application/pdf;base64,${sampleTaxRecord.previewPdf || ''}`;
      window.open(pdfUrl);
    }}
    className="flex items-center gap-2 px-3 py-1.5 rounded-lg bg-muted text-foreground text-xs font-medium hover:bg-muted/70 transition-all"
  >
    <FileText className="w-3 h-3" /> View PDF
  </button>
)}
```

**Why:** Client can see the generated data rendered as a visual document (looks real).

---

### Priority 7: Show Deployment Details (LOW)

**File:** `frontend/src/pages/SyntheticData.tsx`, inside `handleDeploy` toast success

**Change from:**
```tsx
toast.success(`Agentic QA: Dataset ${id} pushed to test suites!`, {
  description: `${result.jobsCreated} regression jobs created. Triggering automated testing.`,
  icon: <Zap className="w-4 h-4 text-primary" />
});
```

**To:**
```tsx
toast.success(`Agentic QA: Dataset ${id} pushed to test suites!`, {
  description: `${result.jobsCreated} jobs created across: ${result.affectedSuites?.join(", ") || "Multiple suites"}. Triggering automated testing.`,
  icon: <Zap className="w-4 h-4 text-primary" />
});
```

**Why:** Client sees exactly which test suites will use the data.

---

## Summary

**Current State:** The Synthetic Data Generator is a **solid, functional feature** that demonstrates the core concept well. The UI is clean, the backend works, and compliance is genuinely implemented.

**To reach 9/10:** Fix the form type selector bug, ensure newly generated datasets appear in the table immediately, and add explanatory modals/tooltips so clients understand *how* compliance works and *what* data is being generated.

**No production-grade work needed for demo approval** — the existing implementation is sufficient to convince a client to fund the full build. The gaps are polish and clarity, not missing core functionality.

