# ARC-SPEC-2026-EPISTEMIC-01
## The Epistemic Network Protocol (ENP) Master Specification

**Status:** v1.3.1-LOCKED | **Lifecycle:** LOCKED / MASTER ANCHOR  
**Anchor Hash:** `A-77-DELTA-SHIELD-LOCKED` | **Primary Suite DOI:** [10.5281/zenodo.22665852](https://doi.org/10.5281/zenodo.22665852) | **Master Errata DOI:** [10.5281/zenodo.23069559](https://doi.org/10.5281/zenodo.23069559) (ARC-ERR-2026-001)  
**Functorial Bridge DOI:** [10.5281/zenodo.23525986](https://doi.org/10.5281/zenodo.23525986) (ARC-PUB-2026-DSG-BOOK3) | **Inverse Specification DOI:** [10.5281/zenodo.23574285](https://doi.org/10.5281/zenodo.23574285) (ARC-PUB-2026-INV01) *(4-repo scope; no re-tag)* | **AEA DOI:** [10.5281/zenodo.23602191](https://doi.org/10.5281/zenodo.23602191)

---

> **Release Note:** Older text in the frozen 1.3.1-LOCKED release body (32e42a7) is superseded on main by ARC-ERR-2026-001 and the 4-repo scope note.

### Executive Overview

**`ARC-SPEC-2026-EPISTEMIC-01`** defines the **Epistemic Network Protocol (ENP)**—an open, language-agnostic engineering standard for zero-trust, bounded cognitive execution in autonomous systems.

This repository functions as the **upstream keystone specification layer** for the Arcstone open-core ecosystem. It establishes the mathematical invariants, temporal bounds, memory caps, and dominance lattices to which all downstream execution engines must conform.

---

### Core Specification Invariants

1. **System Invariants (`I_1`–`I_3`):**
   * **`I_1` (Non-Authorization Safety):** `D(a) = DENY => Delta_external(a) = 0`. Zero side-effects on authorization denial.
   * **`I_2` (Single-Use Capability Bounding):** One Valid Claim => At Most One Actuation.
   * **`I_3` (Producer Non-Provenance):** Untrusted Producer != Protected Resource.

2. **Network Invariants (`N_1`–`N_3`):**
   * **`N_1` (Non-Transitive Authority):** Downstream sub-agents cannot inherit ambient authority.
   * **`N_2` (Epistemic Debt Containment):** Triggers POSIX 10 FREEZE when generation rates outpace verification.
   * **`N_3` (Multi-Sovereign Gate):** Requires dual-signature authorization for high-consequence actuation.

3. **Hardware & Execution Bounds:**
   * **Temporal Override Clamp:** `tau_override <= 11.99ms` (Soft yield ceiling at `11.00ms`).
   * **Static Memory Envelope:** `S_max <= 4096B` static payload buffer limit (`#![no_std]`, zero heap).
   * **Sovereign Constancy:** `C_ops = 0` (Zero Operational / Founder Drag).

4. **Operational Poset Dominance Hierarchy (Normative Lock per ARC-ERR-2026-001):**
   State transitions and kernel signals must obey the 6-tier operational poset ($E$):
   $$\text{BREACH (POSIX 40)} \succ \text{REFUSAL (POSIX 32)} \succ \text{CORRUPT (POSIX 30)} \succ \text{PWC (POSIX 12)} \succ \text{FREEZE (POSIX 10)} \succ \text{PASS (POSIX 0)}$$
   * **Pre-Ingress Bounded Join-Semilattice ($L$):** $L = \{\bot\text{ (PASS)}, \ell_1\text{ (PWC)}, \ell_2\text{ (CORRUPT)}, \ell_3\text{ (REFUSAL)}, \top\text{ (BREACH)}\}$ evaluated in $\mathcal{O}(1)$ time.
   * **Functorial Translation Bridge ($\Phi : L \to E$):** Finitely coproduct-preserving covariant functor mapping $L$ faithfully into operational hierarchy $E$, where $\text{Im}(\Phi) = \{0, 12, 30, 32, 40\}$.
   * **Endofunctorial Yield Invariant:** POSIX Exit 10 (`FREEZE`) operates strictly outside $\text{Im}(\Phi)$ as an internal runtime rate-limiting/scheduling clamp ($\tau_{\text{override}} \le 11.99\text{ ms}$). Pending Worker Clearance (PWC) is normatively locked exclusively to POSIX Exit 12.

---

### Ecosystem Topology

This specification designates the following downstream repositories (publisher-asserted topology; not an independent conformance receipt):

- [`arcstone-continuity-core`](https://github.com/trencinodin-stack/arcstone-continuity-core): Path A `#![no_std]` Rust Execution Engine & TS Test Harness.
- [`arcstone-mcp-sidecar`](https://github.com/trencinodin-stack/arcstone-mcp-sidecar): Model Context Protocol Fail-Closed Execution Proxy.
- [`arcstone-path-a-ingress-lab`](https://github.com/trencinodin-stack/arcstone-path-a-ingress-lab): Edge Pre-Filtering & Ingress Testbed.
- [`arcstone-adaptive-producer-lab`](https://github.com/trencinodin-stack/arcstone-adaptive-producer-lab): Upstream Candidate Generator & Evidence Lab.

---

### Governance & Flagplant Policy

In accordance with `C_ops = 0`, this upstream specification operates as a **Locked Canonical Reference Standard**. Direct mutations, issues, and pull requests on this repository are disabled by design. Downstream implementations and feature proposals are managed via [`arcstone-continuity-core`](https://github.com/trencinodin-stack/arcstone-continuity-core).
