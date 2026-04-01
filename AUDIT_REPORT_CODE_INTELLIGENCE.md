# Audit Report: Code Intelligence Engine

**Feature:** Code Intelligence Engine (Commit & Pull Request Impact Analysis)

**Rating:** 3 out of 10

---

## What Was Expected

The Code Intelligence Engine should provide a visual, interactive interface where users can paste in a Git commit SHA or pull request number and immediately see:
1. A dependency graph visualization showing which services, modules, and API endpoints are affected
2. An impact assessment indicating which test suites must run and their scope (unit/integration/regression)
3. AI-driven recommendations for test coverage gaps based on the change complexity

This feature should eliminate manual assessment of "what do I need to test after this commit" — the system tells you.

---

## What Is Actually Built

The feature is referenced in the codebase but not meaningfully implemented as a user-facing screen:

- **Dashboard page** contains a "View Commit Analysis" button and mentions "high complexity commits detected in FormsEngine" in a risk card
- **Button action**: Clicking "View Commit Analysis" navigates to /analytics, but does not show any commit/PR-specific analysis
- **Analytics page** displays test coverage heatmaps and defect predictions — unrelated to commit analysis
- **Glossary data** references "Code Intelligence Engine" only as the data source for the "Defect Density" KPI metric
- **SelfHealing page** mentions "Pull Request #8821" in a mock toast notification, but this is not part of any actual feature
- **No Git integration**: Zero connection to GitHub/GitLab APIs or any VCS
- **No dependency graph**: No visualization of service relationships or impact chains
- **No commit input UI**: Users cannot paste a commit SHA or PR number anywhere

---

## Gap Analysis

1. **Missing Core Feature Screen**
   - No dedicated page or modal for entering a commit/PR identifier
   - No routing path like `/code-intelligence`, `/impact-analysis`, or `/commit-impact`
   - Dashboard button labeled "View Commit Analysis" does not actually show commit analysis

2. **Missing Data Pipeline**
   - No backend endpoint to analyze commits (no `/api/commit-analysis`, `/api/impact-assess`, etc.)
   - No data model for storing commit metadata (changed files, affected services, etc.)
   - No dependency graph data structure or API

3. **Missing Visualization Components**
   - No dependency graph renderer (D3.js, Cytoscape, or similar)
   - No impact heatmap showing which modules/services are affected
   - No service-to-test mapping display
   - No recommendation cards with actionable test guidance

4. **Missing Mock/Demo Data**
   - No dummy commits or PR data
   - No hardcoded dependency relationships (e.g., "changing Tax Organizer affects K-1 Parser and Report Generator")
   - No simulated impact assessments

5. **Broken Navigation**
   - "View Commit Analysis" button navigates to /analytics instead of a commit analysis screen
   - No breadcrumb or context showing this page is about commit impact
   - Confusing UX: coverage heatmap page labeled as "commit analysis"

6. **Missing Sidebar Menu Item**
   - No menu entry in AppSidebar for Code Intelligence / Impact Analysis
   - Feature is completely hidden from main navigation

---

## Recommendations to Achieve 9+ Rating

### Phase 1: Create the Feature Screen

**File:** `frontend/src/pages/CodeIntelligence.tsx` (NEW)

Create a dedicated page with three main sections:
1. **Input Section** (top): Text field to paste commit SHA or PR number
2. **Dependency Graph** (left): Force-directed graph showing affected services
3. **Impact Report** (right): Table listing affected test suites with recommendations

**Example mock data structure:**
```typescript
const mockCommitAnalysis = {
  commit: "abc123d",
  message: "Refactor Tax Organizer business logic",
  files: ["src/tax-organizer.ts", "src/utils/calculations.ts"],
  affectedModules: [
    { name: "Tax Organizer", impactLevel: "HIGH", testsNeeded: ["Integration", "Regression"] },
    { name: "1040 Parser", impactLevel: "MEDIUM", testsNeeded: ["Unit", "Integration"] },
    { name: "K-1 Logic", impactLevel: "LOW", testsNeeded: ["Unit"] },
    { name: "Report Generator", impactLevel: "MEDIUM", testsNeeded: ["Integration"] }
  ],
  estimatedTestTime: "4.5 hours",
  confidence: 94
};
```

### Phase 2: Create the Dependency Graph Component

**File:** `frontend/src/components/charts/ImpactDependencyGraph.tsx` (NEW)

Use Recharts treemap or a simple D3-based graph to show:
- **Nodes**: Microservices (Tax Organizer, Gateway, Workpapers, API, etc.)
- **Edges**: Dependencies between services
- **Node Colors**: Green (not affected), Yellow (medium impact), Red (high impact)
- **Selected change**: Highlight the changed module and all downstream dependents

**Example layout:**
```
┌─────────────────────────────────────────┐
│  Commit: abc123 - Tax Organizer refactor│
├─────────────────────────────────────────┤
│                                         │
│    [CHANGED]              [AFFECTED]    │
│  Tax Organizer ──────→ 1040 Parser      │
│     ↓                       ↓           │
│  Calculations ──────→ K-1 Logic         │
│     ↓                       ↓           │
│  Utils ──────→ Report Generator         │
│                                         │
└─────────────────────────────────────────┘
```

### Phase 3: Backend Endpoint for Mock Impact Analysis

**File:** `backend/src/routes/code-intelligence.ts` (NEW)

Create `POST /api/code-intelligence/analyze` that:
- Accepts `{ commit: string; repo: string }`
- Returns mock impact data with affected services and test recommendations
- Examples for different commit types:
  - Core tax logic → HIGH impact on all test suites
  - UI refactor → MEDIUM impact on self-healing + integration tests
  - Configuration change → LOW impact on unit tests only

**Example response:**
```json
{
  "commit": "abc123",
  "analysis": {
    "impactLevel": "HIGH",
    "affectedServices": [
      {
        "name": "Tax Organizer",
        "changeType": "Logic Refactor",
        "testCoverage": "94%",
        "requiredTests": ["Unit", "Integration", "E2E Regression"],
        "estimatedTime": "2.5 hrs"
      }
    ],
    "dependencyChain": {
      "changed": "Tax Organizer",
      "impacts": ["1040 Parser", "K-1 Logic", "Report Generator"]
    },
    "recommendation": "Run full regression suite for Enterprise tenants. Run integration tests for all downstream services."
  }
}
```

### Phase 4: Update Navigation & Router

**File:** `frontend/src/components/layout/AppSidebar.tsx`

Add to `navItems`:
```typescript
{ path: "/code-intelligence", label: "Code Intelligence", icon: GitBranch }
```

**File:** `frontend/src/App.tsx`

Add route:
```typescript
<Route path="/code-intelligence" element={<CodeIntelligence />} />
```

### Phase 5: Fix Dashboard Button

**File:** `frontend/src/pages/Dashboard.tsx`

Change button action from:
```typescript
navigate("/analytics");
```

To:
```typescript
navigate("/code-intelligence");
```

Update button text context to make it clear this shows commit impact analysis, not coverage trends.

---

## Why This Matters for Client Approval

When a client sees this demo, they should:
1. **Understand immediately**: This feature saves time by automating "what do I test"
2. **See a realistic flow**: Paste in a commit → get back a dependency graph and test plan
3. **Feel confident**: Dummy data with realistic module names (Tax Organizer, Gateway, etc.) and plausible relationships make it credible
4. **Visualize value**: A nice dependency graph, even if mock, demonstrates the concept better than text

The current demo gives confusing signals — a button says "analyze commit" but shows coverage metrics. Fixing this builds trust.

---

## Estimated Build Time

- **Phase 1** (Feature page): 2-3 hours
- **Phase 2** (Dependency graph component): 3-4 hours  
- **Phase 3** (Backend endpoint): 1 hour
- **Phase 4** (Navigation): 30 minutes
- **Phase 5** (Fix button routing): 15 minutes

**Total:** 6.5-8.5 hours for a fully convincing demo-ready feature.
