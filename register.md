# SRS findings register — cycle 1 (manual panel pass, 2026-08-18)
Source: hand-executed C-S4-style review + protolint (declared OS-1 subset). Append-only.

| Id | Sev | Dim | Finding | Evidence |
|---|---|---|---|---|
| **SRS-F01** | **Major** | P5 / P11 | **Rule/witness conflict — NG-S1 vs W-PRS2-N.** NG-S1: "No component writes to `spec.md`." W-PRS2-N: the surface "requires the explicit merge command, **merges on it**" — a component writing `spec.md`. PR-S2 clause (a)'s property ("hash unchanged across any agent turn") is false on the nominal merge turn. **P5 HALT stands at PR-S2.** | Part II §13 vs Part I §9 |
| **SRS-F02** | Major | P8 | **Unhomed journey steps + false "Clean." claim.** J-S4 step 2 (registrar ratifies) and J-S2 step 3 (operator merges) map to no listed capability; coverage maps assert clean. Method observation **MO-1**: the method has no actor model and no provision for cross-document journey steps. | Part I §2 |
| **SRS-F03** | Minor | P2 | §10 precondition is keyword-free (protolint: 0 BCP-14 tokens in §10) — normative in force, invisible to keyword-branch extraction. Method observation **MO-2**: P2.1's two identification branches diverge; O-01 must implement both or keyword extraction under-extracts. | protolint census |
| **SRS-F04** | Minor | P6 | C-S6 (and C-S7 outside its witness) lack explicit determinism notes ("bit-stable given inputs"). | Part I §3 |
| **SRS-F05** | Minor | P10 | Reciprocity tables are exemplar-level ("e.g.") rather than enumerated. | Part I §11, Part II §15 |
| **SRS-F06** | Registered (fixture) | — | linklet R1 scheme-case ambiguity (`HTTPS://`) — the live catch from W-CS5-Δ2, now filed rather than merely announced. Deferred to linklet's own cycle. | Part I §3/W-CS5-Δ2 |
| **SRS-F07** | Trivial | — | `H-SRS` lacks a definition site (bold convention). Protolint heuristic noise documented: false-flags table-defined seams; missed H-SRS. | protolint + manual |

## Cycle-1 close-out (appended 2026-08-18; rows above unamended)
| Id | Sev | Dim | Finding | Evidence |
|---|---|---|---|---|
| **SRS-F08** | Minor (process) | — | **Merge-fidelity gap.** prop-001 Blocks 2 and 5 were descriptive rather than literal, so shown-diff = applied-diff could not be byte-verified for them; the applied text is recorded in walk-001 and the v0.1→v0.2 diff. Confirms the built C-S8's literal-diff contract as load-bearing — the hand pass fell short of the system it serves. | merge pass |

Dispositions applied as drafted in prop-001: F01–F05, F07 **resolved** (merged; walk-001 discharged); F06 **deferred** (filed against fixtures/linklet, stands); F08 **resolved by record** (this entry + ledger; structural fix is C-S8 itself). MO-1, MO-2 remain **deferred to method cycle 5**. No finding deleted or edited — PR-S1 holds.
