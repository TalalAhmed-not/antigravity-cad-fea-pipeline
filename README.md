# Antigravity Autonomous CAD–FEA–Notion Engineering Pipeline

![Antigravity](https://img.shields.io/badge/Orchestrator-Google%20Antigravity-0EA5E9?style=for-the-badge)
![Fusion 360](https://img.shields.io/badge/CAD-Autodesk%20Fusion%20360%20MCP-F97316?style=for-the-badge)
![ANSYS](https://img.shields.io/badge/FEA-ANSYS%20Mechanical%202026%20R1-FFB71B?style=for-the-badge)
![Notion](https://img.shields.io/badge/Reporting-Notion%20MCP-111827?style=for-the-badge)

<p align="center">
  <img src="assets/pipeline_architecture.png" alt="Antigravity Autonomous CAD-FEA-Notion Pipeline Architecture" width="100%" />
</p>

> **Executive Summary** — Designed, configured, and deployed an **AI-orchestrated engineering automation pipeline** connecting **Autodesk Fusion 360**, **ANSYS Workbench / Mechanical (2026 R1)**, **Google Drive**, and **Notion** through **Google Antigravity**. By codifying domain-specific engineering invariants into modular agent skills and strict safety guardrails, the pipeline compresses end-to-end CAD audit, nonlinear FEA execution, standardized `1920×1080` visual QA, and portfolio documentation from days into a repeatable, auditable workflow.

---

## 1. Why I Built This Pipeline

Traditional mechanical and aerospace FEA workflows suffer from three recurring bottlenecks:
1. **Dirty CAD-to-FEA Handoffs:** Sliver faces, micro-fillets, and unintended solid interferences cause mesher failures and hours of manual geometry cleanup.
2. **Repetitive Solver & Post-Processing Overhead:** Re-applying boundary conditions, verifying static equilibrium (`ΣF ≈ 0`), exporting consistent report figures, and archiving portable `.wbpj` packages across design iterations is error-prone.
3. **Fragmented Documentation:** Simulation metrics, plots, and design decisions often stay buried in local folders instead of flowing cleanly into team trackers and engineering portfolios.

This pipeline solves all three by turning **Antigravity** into a **strictly governed engineering orchestrator** that drives native commercial CAD/FEA kernels (never toy approximations) while enforcing hard physics, licensing, and human-in-the-loop approval gates.

---

## 2. System Architecture (5-Stage Workflow)

| Stage | Tool / Bridge | Automated Engineering Actions | Hard Guardrails & Invariants |
| :--- | :--- | :--- | :--- |
| **1. CAD Pre-Flight & Repair** | **Autodesk Fusion 360 MCP** | Single-call geometry audit (body count, interference, unit scale), sliver defeaturing, watertight fastener proxy creation (`TemporaryBRepManager`), root-level transform seating, **AP214 STEP** export. | **Copy-before-mutate** (never alters master design); explicit `cm`/`kPa` unit conversion; **`0.000 mm³` interference** required before export. |
| **2. Structural & Nonlinear FEA** | **ANSYS Workbench / Mechanical (2026 R1)** | Visible interactive GUI launch (`Interactive=True`), quadratic meshing (`SOLID187`/`SHELL281`), nonlinear frictional contact & multi-step bolt pretension, `try/except` command logging, `metrics.json` extraction. | **Student node budget `≤ 75k` quadratic nodes**; mandatory **static equilibrium check (`ΣF ≈ 0`, `ΣM ≈ 0`)**; CONU `α > β` base gap preserved (`NoAdjust`, Augmented Lagrange). |
| **3. Standardized Visual QA** | **ANSYS Graphics Export + Vision QA** | Automated `1920×1080` white-background PNG export using `GraphicsImageExportSettings` with `1.6×` bounding-box framing check; sequential naming (`Fig01–Fig13`) and `README_Figure_Index.md` generation. | Every exported PNG is **visually inspected** for framing, clipping, and legend readability before archiving or publishing. |
| **4. Dual Cloud Archiving** | **Google Drive (Dynamic Root)** | Auto-saves portable `.wbpj` archives, `metrics.json`, and figure packs to `<MY_DRIVE>\ANSYS\...\<Model>_<YYYY-MM-DD>\`. | **Dynamic drive-letter resolution** (never hardcodes `T:\` or `G:\`); strict `.git` isolation out of Drive; automated post-task temp cleanup. |
| **5. Portfolio & Log Publishing** | **Notion MCP** | Queries `ANSYS FEM Simulation Log` first to update existing `Pending`/`In Progress` rows (zero duplicates), populates full schema, and embeds verified figures. | **Mandatory `[Y/n]` terminal approval gate** before any Notion write; `notion-fetch` before update to preserve child pages. |

---

## 3. Orchestration & Reliability Engineering

To prevent silent failures or runaway agent loops during commercial CAD/FEA execution, the pipeline uses a **3-tier context-loading & circuit-breaker architecture**:

- **Modular Engineering Skills:** Domain rules are isolated into reusable skills (`fusion-cad-audit-repair`, `ansys-structural-fea`, `conu-nonlinear-contact-fea`, `fea-report-visuals`, `notion-fem-publisher`, `cli-context-hygiene`) loaded only when needed.
- **2-Strike Circuit Breaker:** If any CAD API, ANSYS `SendCommand`, or shell call fails twice with the same error, execution halts immediately and surfaces the exact diagnostic error instead of guessing.
- **Strict Real Solvers Only:** No fabricated FEA numbers or surrogate guesses — every stress, deflection, safety factor, and reaction force comes directly from ANSYS MAPDL / Mechanical and is verified via `metrics.json`.

---

## 4. Where This Pipeline Is Used in Production

This workflow has already powered multiple aerospace, tribology, and academic structural projects:

| Production Project | Pipeline Stages Used | Verified Outcome |
| :--- | :--- | :--- |
| [**Neues Fliegen 2027 — Detachable CFRP Wing Joint (+9.0g)**](https://github.com/TalalAhmed-not/nfc27-cfrp-wing-joint-fea) | Fusion 360 Audit/Repair → ANSYS 2-Step Nonlinear FEA → 13× `1920×1080` Figures → Notion | `0.000 mm³` interference, `68,698` nodes, `0.003%` equilibrium error, `SF ≥ 3.40` cleared |
| [**CONU® Self-Locking Nut — Nonlinear Contact FEA**](https://github.com/TalalAhmed-not/conu-nonlinear-fea-tribometer) | ANSYS 4-Step Frictional Contact (`Augmented Lagrange`, `NoAdjust`) → XZ Cross-Section Pack | `64,330` nodes, confirmed inward conical bending (`u_r < 0`) & `+41%` contact area |
| [**HAW Hamburg FEM Lab 4 & Lab 5 (Yacht Mast & Chladni Violin)**](https://github.com/TalalAhmed-not/ansys-fem-labs-structural-modal) | ANSYS Static/Buckling & Modal (`SHELL281`) → Automated `Fig01–Fig13` Export → Notion | 13 standardized modal figures + full portable `.wbpj` & `metrics.json` archive |

### Sample Automated Pipeline Outputs

<table>
  <tr>
    <td width="33%" align="center">
      <img src="assets/Fig01_CAD_Joint_D1_Isometric_Overview.png" alt="Fusion 360 Watertight CAD" /><br/>
      <sub><b>Stage 1:</b> Fusion 360 watertight 18-body CAD audit (<code>0.000 mm³</code> interference)</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/Fig08_FEA_VonMises_Stress_Full_Assembly.png" alt="ANSYS Nonlinear FEA" /><br/>
      <sub><b>Stage 2 & 3:</b> ANSYS +9.0g nonlinear FEA & auto-framed <code>1920×1080</code> export</sub>
    </td>
    <td width="33%" align="center">
      <img src="assets/Fig08_Spruce_Mode07_Nodal.png" alt="Automated Modal Analysis" /><br/>
      <sub><b>Stage 3 & 4:</b> Automated Chladni modal nodal pattern (<code>Fig08</code>) archived with <code>metrics.json</code></sub>
    </td>
  </tr>
</table>

---

## How the Agent Is Conditioned (High-Level Teaser)

Instead of relying on ad-hoc chat prompts, the orchestrator is trained with a **layered, private engineering rulebook** distilled from real CAD–FEA debugging sessions *(raw prompts, machine configs, and internal SOPs kept private)*:

- **3-Tier Dynamic Context Loading:** Trivial commands execute immediately; single-tool tasks load only lightweight environment pointers; full multi-tool CAD–FEA–Notion runs automatically load the matching engineering SOP and domain invariants.
- **Modular Engineering Playbooks (SOPs):** Dedicated, reusable knowledge bundles govern:
  - *Fusion 360 → ANSYS Handoff:* unit safety, copy-before-mutate repair, sliver defeaturing, and AP214 STEP export.
  - *UAV DFM & CAD Modeling:* printable clearances, fastener seating, and structural load-path hygiene.
  - *Simulation Archiving & Equilibrium:* portable `.wbpj` + `metrics.json` packaging and mandatory `ΣF ≈ 0` / `ΣM ≈ 0` checks.
  - *Automated Notion Reporting:* schema-checked updates to existing rows, standardized `1920×1080` figure indexing, and human-in-the-loop `[Y/n]` gates.
- **Cross-Machine Portability & Safety:** Separate hardware/GPU routing profiles let the same agent workflow run consistently across workstations while keeping credentials, secrets, and `.git` repos strictly isolated from cloud storage.

---

## Live Production Proof: Automated Notion Reports (Captured from NFC 27 NLG)

Every screenshot below was generated and published automatically by the **Antigravity CAD → FEA → Notion** integrated CLI workflow:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/notion_nlg_01.png" alt="Live BOM and Filament Trade Study" /><br/>
      <sub><b>Stage 5 (Notion)</b> — Auto-synced BOM &amp; embedded HTML5 Filament Trade Study infographic.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/notion_nlg_03.png" alt="Fusion 360 CAD Build-Up" /><br/>
      <sub><b>Stage 1 &amp; 3 (CAD Snapshots)</b> — Standardized <code>1920×1080</code> Fusion 360 build-up gallery (Stages 3–6).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/notion_nlg_04.png" alt="ANSYS FEA Dashboard" /><br/>
      <sub><b>Stage 2 &amp; 5 (FEA Dashboard)</b> — Multi-material sweep, TopOpt &amp; rib Safety Factor summary chart.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/notion_nlg_06.png" alt="ANSYS Deformation Contours" /><br/>
      <sub><b>Stage 2 &amp; 3 (ANSYS Plots)</b> — Side-by-side <code>PAHT-CF</code> vs. <code>Al 7075-T6</code> deformation contours.</sub>
    </td>
  </tr>
</table>

---

## 5. How to Use & Adapt This Workflow

1. **Pre-Flight Your CAD First:** Always run the Fusion 360 single-call audit on a duplicated export component to confirm `0.000 mm³` interference and clean AP214 STEP output before opening ANSYS.
2. **Respect Solver & License Budgets:** Target `≤ 75k` quadratic nodes for ANSYS Student in-core solves, and keep interactive GUI visibility (`Interactive=True`) enabled so solver progress and contact convergence can be monitored live.
3. **Never Skip Equilibrium & Visual QA:** Confirm `ΣF ≈ 0` / `ΣM ≈ 0` in `metrics.json` and visually inspect every `1920×1080` figure before publishing to Notion or sharing with stakeholders.
4. **Keep Human-in-the-Loop Gates:** Maintain `[Y/n]` confirmation prompts before writing to shared Notion databases or pushing public GitHub updates.

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>
