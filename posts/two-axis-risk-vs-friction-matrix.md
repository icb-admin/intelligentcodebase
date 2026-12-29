Collapsing CVSS severity, reachability, exploitability, and upgrade effort into a single black-box score hides the exact trade-off engineering and security leaders need to discuss.

A `9.8` CVE in an unreachable test utility shouldn't trigger the same panic as a `7.5` actively exploited bug sitting behind a public REST endpoint. Likewise, a low-friction patch bump is an easy win even at medium risk, while a major framework migration requires planning and compensating controls.

### Separate Risk From Effort

To make every verdict transparent and defensible to both a VP of Engineering and an AppSec auditor, split the decision into **two independent axes**.

#### Axis A: Effective Risk Score (`R_eff`, 0–100)

This answers: *What is the actual probability and impact of this vulnerability being exploited in our codebase?*

```text
R_eff = min(100, CVSS_norm * Reachability_W * Exploitability_M * Exposure_M)
```

- **`CVSS_norm` (0–100):** Base CVSS score multiplied by 10 (e.g., `7.5` -> `75`).
- **`Reachability_W`:**
  - `1.00` — Confirmed reachable from an entry point
  - `0.60` — Dynamically probable (reflection, DI, proxies)
  - `0.25` — Library present on classpath, vulnerable method unreachable
  - `0.05` — Dead or test-only path
- **`Exploitability_M`:**
  - `1.30` — In CISA KEV or active public PoC
  - `1.10` — High EPSS (`>= 0.10`)
  - `0.85` — Medium EPSS (`0.01` to `< 0.10`)
  - `0.60` — Low EPSS (`< 0.01`)
- **`Exposure_M`:** `1.20` (internet-facing), `1.00` (internal authenticated), `0.70` (isolated batch/CLI).

#### Axis B: Upgrade Friction Score (`F`, 1–10)

This answers: *How much engineering effort and regression risk does bumping this dependency introduce?*

```text
F = SemVer_base + BreakingDiff + TransitiveBlast   // capped at 10
```

- **`SemVer_base`:** Patch (`1`), Minor (`3`), Major (`6`).
- **`BreakingDiff` (0–3):** Bytecode API diff between current and target JARs (`0` = no breaking calls, `3` = removed/renamed methods your code invokes).
- **`TransitiveBlast` (0–2):** `0` for isolated leaf deps, `1` for 1–3 sibling bumps, `2` for framework-level parent starter shifts.

### The Deterministic Decision Matrix

| Effective Risk (`R_eff`) | Low Friction (`F <= 3`) | Medium Friction (`F = 4–6`) | High Friction (`F >= 7`) |
| :--- | :--- | :--- | :--- |
| **Critical / High (`>= 60`)** | **UPGRADE NOW** (Auto-PR) | **UPGRADE NOW** (With migration brief) | **PATCH / MITIGATE** (Backport / WAF / pin) |
| **Medium (`25–59`)** | **UPGRADE NOW** (Next sprint win) | **DEFER** (`under_investigation`, 60–90d) | **DEFER + CONTROL** (Next major cycle) |
| **Low (`< 25`)** | **SUPPRESS (VEX)** or cheap bump | **SUPPRESS (VEX)** (90–180d TTL) | **SUPPRESS (VEX)** (180d TTL) |

### Three Non-Negotiable Auditor Guardrails

Pure math should never override compliance reality. Always apply these overrides before emitting a verdict:

1. **The KEV Override:** If a CVE is in CISA KEV *and* reachability is `Confirmed` or `Probable`, it automatically routes to **UPGRADE NOW** or **PATCH / MITIGATE**.
2. **Expiring Suppressions (TTL):** No `SUPPRESS (VEX)` statement is permanent. Every generated OpenVEX file carries an `expiration_date` and is re-evaluated automatically whenever the call graph changes.
3. **Unknown Reachability Fail-Safe:** If reflection, SpEL, or dynamic proxies prevent proving a method is unreachable, default `Reachability_W` to `0.60` (`Probable`) rather than falsely marking it safe.
