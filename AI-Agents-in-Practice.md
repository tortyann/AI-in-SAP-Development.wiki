# AI Agents in Practice

**Some sample scenarios**

1. Automated ABAP Code Review & Refactoring

Agent reviews legacy ABAP code, identifies performance bottlenecks, dead code, or non-compliant patterns, and suggests or applies refactored versions.

# Automated ABAP Code Review & Refactoring Agent — SAP S/4HANA 2023

## What the Agent Does (Scope)

The agent connects to your SAP system, pulls ABAP source code, analyzes it against a ruleset (performance, clean code, S/4HANA compatibility), and either suggests or automatically applies refactored versions — with a review/approval loop before any write-back.

---

## Prerequisites Checklist

### SAP System Access

- [ ] SAP S/4HANA 2023 (on-premise or RISE) with SP level ≥ 00
- [ ] SAP GUI or SAP Business Client access for initial setup/testing
- [ ] RFC-enabled system (RFC connections open to external tools)
- [ ] A dedicated technical user (Dialog or System) with the following authorizations:
  - `S_DEVELOP` — read/write access to ABAP Workbench objects
  - `S_RFC` — RFC function group access
  - `S_ADMI_FCD` — for reading system metadata
  - `S_TRANSPRT` — if agent writes changes into transport requests

### ABAP Source Code Access Layer

- [ ] **Function modules or BAPIs available** for reading source code:
  - `READ_TEXT` / `CLIF_SOURCE_GET` for class/interface sources
  - `RPY_PROGRAM_READ` for programs and includes
  - `SEO_CLASS_GET_SOURCE` for OO ABAP
- [ ] **ATC (ABAP Test Cockpit)** activated and configured (transaction `ATC`)
- [ ] **SCI (SAP Code Inspector)** activated (transaction `SCI`) — ATC runs on top of this
- [ ] At least one custom ATC check variant defined for your coding standards

### Development & Transport Infrastructure

- [ ] A dedicated **development package** (e.g., `ZAGENT_REVIEW`) for agent-created objects
- [ ] An open **transport request** (Workbench) for any write-back of refactored code
- [ ] **CTS (Change & Transport System)** configured and operational
- [ ] **versionable objects** — ensure ABAP version management is active (`SE80` → Version History)

---

## Tools & Technologies Needed

### 1. Agent Orchestration (External)

- [ ] **Python 3.11+** runtime (where the agent logic lives)
- [ ] **LangChain** or **LangGraph** for agent loop / tool-calling framework
- [ ] An **LLM API key** (Claude via Anthropic API, or GPT-4o via Azure OpenAI — both work)
- [ ] Vector store for code embedding/similarity (e.g., **ChromaDB** or **pgvector**) — needed if doing semantic dead-code detection across large codebases

### 2. SAP Connectivity Layer

- [ ] **PyRFC** (`pyrfc` Python library) — Python bindings for SAP RFC/BAPI calls
  - Requires SAP **NW RFC SDK** (downloadable from SAP Support Portal, S-user needed)
- [ ] Alternatively: **SAP Cloud Connector** + **SAP BTP Destination Service** if hosted on BTP
- [ ] RFC destination configured in SAP (`SM59`) pointing to the system
- [ ] **OData services** (optional but useful): `/sap/opu/odata/sap/` services for metadata

### 3. ABAP Static Analysis Tools

- [ ] **ATC with remote execution** enabled — lets the agent trigger ATC runs via RFC
  - Function module: `ATC_RUN` (or newer API in S/4HANA 2023)
- [ ] **abaplint** (open-source, runs externally) — for offline rule-based linting without RFC
  - Requires exporting source files as `.abap` flat files
- [ ] **abapOpenChecks** — plug-in check library for SCI/ATC (install via ABAP transport)

### 4. Code Write-Back (Optional but Needed for Auto-Refactor)

- [ ] RFC-capable function modules for writing source:
  - `RPY_PROGRAM_INSERT` — insert/update program source
  - `SEO_CLASS_CREATE` / `SEO_METHOD_CREATE` — for OO objects
- [ ] Confirm these FMs are **RFC-enabled** in your system (some require custom wrappers)
- [ ] A **dual-approval workflow** mechanism: either a custom BRF+ rule, or an external ticketing integration (Jira/ServiceNow) before write-back is triggered

### 5. Infrastructure & Deployment

- [ ] **Docker** (for packaging the agent and its dependencies)
- [ ] A server or VM with **network line-of-sight to SAP application server** (port 33XX or 48XX for RFC)
- [ ] If BTP-hosted: **SAP BTP subaccount** with Cloud Foundry or Kyma runtime
- [ ] Logging/observability: **Elastic**, **Splunk**, or even just structured file logging — you'll want an audit trail of every change the agent suggests or applies

---

## Key SAP-Specific Constraints to Validate

- [ ] Confirm **RFC user** is not locked by login/3 security policy
- [ ] Confirm ATC is **not restricted to foreground only** in your system settings
- [ ] Verify that `RPY_PROGRAM_READ` and related FMs are in the **RFC-enabled function group** on your system (some basis teams restrict these)
- [ ] Check if **modification assistant** is enforced — this affects whether SAP standard objects can even be touched
- [ ] Agree with your Basis team on **transport lane** the agent writes into (Dev only, never Q or P directly)

---

## Nice-to-Have (Accelerators)

- [ ] **abap2xlsx** or similar — if you want the agent to output findings as Excel reports
- [ ] **SAP BTP AI Core** — if you want to keep the LLM calls within the SAP ecosystem/compliance boundary
- [ ] **Git integration** via **abapGit** — lets the agent work with ABAP source in Git repos instead of live RFC calls, which is much safer for the write path

---
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Simplified Approach — What You Actually Need</h1>
<p>Good news: you have the most important things already. Let me reframe this for someone starting from zero on the AI side.</p>
<hr>
<h2>The Honest Simplification</h2>
<p>Forget the full autonomous agent for now. Think of it in <strong>3 phases</strong>, and you only need to get Phase 1 working first.</p>
<hr>
<h2>Phase 1 — "Copy-Paste Assistant" (Start Here, No Setup Needed)</h2>
<p>You don't need PyRFC, LangChain, or any infrastructure yet. You already have everything needed.</p>
<p><strong>How it works:</strong></p>
<ol>
<li>Open your ABAP code in <strong>Eclipse ADT</strong> or <strong>SAP GUI SE38</strong></li>
<li>Copy the code</li>
<li>Paste it into <strong>Claude.ai</strong> (you're already here) with a prompt like:
<blockquote>
<p><em>"Review this ABAP code for performance issues, dead code, and S/4HANA compatibility. Suggest refactored version."</em></p>
</blockquote>
</li>
<li>Get the review back, apply manually in ADT</li>
</ol>
<p><strong>What you get:</strong> 80% of the value, 0% of the infrastructure complexity. This is a legitimate starting point used by real developers.</p>
<hr>
<h2>Phase 2 — VS Code + ABAP Extension (Your Next Step)</h2>
<p>This is where your downloaded VS Code becomes useful.</p>
<h3>What you need to do:</h3>
<ul>
<li>[ ] Install <strong>ABAP remote filesystem extension</strong> in VS Code (<code>abap-remote-filesystem</code>)</li>
<li>[ ] Install <strong>abaplint extension</strong> in VS Code</li>
<li>[ ] Connect VS Code to your SAP system via ADT (same credentials as Eclipse)</li>
</ul>
<p><strong>What you get:</strong> Automatic static analysis highlighting directly in VS Code as you type — like a spell checker but for ABAP quality rules. No AI yet, but this alone catches a lot.</p>
<h3>Effort level: Half a day to configure</h3>
<hr>
<h2>Phase 3 — Actual Agent (Later, When You're Ready)</h2>
<p>Only needed if you want <strong>automation at scale</strong> (hundreds of programs reviewed automatically). This is where Python, PyRFC, and LLMs come in. Don't touch this until Phase 2 is comfortable.</p>
<hr>
<h2>Your Real Checklist Right Now</h2>

Item | Status | Action Needed
-- | -- | --
SAP GUI | ✅ Have it | Nothing
Eclipse ADT | ✅ Have it | Nothing
VS Code | ✅ Have it | Install 2 extensions
Claude.ai access | ✅ You're here | Start using it manually
Python | ❓ | Only needed for Phase 3
PyRFC / RFC SDK | ❓ | Only needed for Phase 3
LangChain / LLM API | ❓ | Only needed for Phase 3


<hr>
<h2>My Recommendation</h2>
<p><strong>Start today with Phase 1.</strong> Pick one real piece of legacy ABAP code from your system, paste it in Claude, and review it. That gives you immediate value and teaches you what good AI-assisted review looks like — before you invest in any infrastructure.</p>
</body></html><!--EndFragment-->
</body>
</html>
---

2. SAP Transport Request Management
Agent monitors, validates, and orchestrates the movement of transport requests across DEV → QA → PROD, catching conflicts or missing dependencies before release.

3. Intelligent Master Data Cleansing
Agent scans master data (vendors, customers, materials) for duplicates, inconsistencies, or missing fields, proposes corrections, and executes approved changes via BAPIs or IDocs.

4. Automated Incident-to-Resolution Workflow
Agent ingests tickets from SAP Solution Manager or ServiceNow, correlates with system logs, diagnoses root cause, and either auto-resolves or drafts a resolution playbook for developers.

5. Dynamic BTP Integration Flow Generation
Agent analyzes source/target system schemas and business requirements, then auto-generates SAP Integration Suite (CPI) iFlows, mappings, and error-handling logic.

6. Regression Test Orchestration for SAP Upgrades
Agent identifies impacted business processes after a patch or S/4HANA upgrade, generates test scripts, executes them via tools like CBTA or Tricentis, and reports pass/fail results with root cause analysis.

