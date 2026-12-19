<!--
Copyright (c) 2026 JG Systems Consulting Ltd. - MPL-2.0 License (see ../LICENSE).
SPDX-License-Identifier: MPL-2.0
-->

# Source Vetting

This is the integrity document for the repository. **No pack is accepted unless its
source clears this rubric.** The whole value of `jgs-uk-defence-knowledge-packs` is that every pack
is redistributable by construction, so a colleague can install it, and we can publish it,
without a copyright or licence breach.

The governing principle:

> **"Free to download" is not "free to redistribute."**

A document you can read for free on a website may still be all-rights-reserved. A
knowledge pack *reproduces and transforms* a source into new files that we then publish.
That is redistribution plus derivative work. It needs an actual grant.

---

## The eligibility tiers

A source must land in **Tier 1 or Tier 2** to be packaged. Tier 3 is case-by-case and
needs a written rationale in the pack's `PACK.yaml`. The Excluded tier is a hard stop.

### 🟢 Tier 1: Public domain (maximum freedom)

Works with no copyright, or an explicit public-domain dedication. Reproduce, transform,
and redistribute freely. Attribution is courtesy, not obligation.

- **US Government works**: not subject to copyright in the US (17 U.S.C. § 105).
  Examples: NASA, NIST, US DoD, FAA publications.
- Look for a **Distribution Statement A** ("Approved for public release; distribution is
  unlimited") on defense documents, or a US-gov-authorship statement.
- CC0 / explicit public-domain dedication.

### 🟡 Tier 2: Open licence (shareable with conditions)

A licence that grants redistribution and (ideally) derivative works. The pack **must
carry the source's conditions forward**: attribution, share-alike, non-commercial,
trademark limits.

- **Creative Commons** BY, BY-SA, BY-NC, BY-NC-SA. (NC and SA propagate to the pack;
  see "Carrying conditions forward" below.)
- **Open Government Licence-style grants** (e.g. UK Open Government Licence v3):
  expressly permit copy, publish, and adapt with attribution. Conditions are captured
  per document (see "Per-document capture (industry)" below).
- Permissive software/content licences (MIT, Apache-2.0, BSD) where they cover the text.

> **Not Tier 2: OMG specifications.** The OMG Specification License *looks* open but its
> public grant is informational-use-only (no network posting, no modification; see the
> Excluded list). Do not classify OMG specs as Tier 2.

### 🟠 Tier 3: Caution (verbatim-only or unclear grant)

Package only with an explicit written justification in `PACK.yaml` and, where the grant
is ambiguous, a note that the maintainers judged it defensible (or sought permission).

- **No-derivatives clauses** (e.g. CC BY-ND). A knowledge pack transforms the source, so a
  strict no-derivatives source is normally **not** packageable, at most a verbatim excerpt
  with heavy citation. Prefer to exclude. (OMG specs are fully **Excluded**; see below.)
- **"Freely available" with no stated licence.** Free download ≠ redistribution grant.
  Treat as Excluded until a real grant is found or permission is obtained.

### 🔴 Excluded: read-only, not redistributable (hard stop)

These are valuable and you may *read and cite* them, but you may **not** package them.
This list exists so the repo never ships something that triggers a takedown.

| Source | Why excluded |
|---|---|
| **ISO 26262, IEC 61508, ISO-SAE 21434** (functional safety, functional safety of E/E systems, road-vehicle cybersecurity engineering standards) | Paywalled, all-rights-reserved; per-user licence model. Hard stop. (programme research 2026-09-24, docs/superpowers ingest bundle.) |
| **RTCA DO-178C / DO-254, SAE ARP4754A / ARP4761** (avionics software/hardware design assurance; civil aircraft systems development and safety assessment) | Paywalled; no redistribution or derivative grant. (programme research 2026-09-24, docs/superpowers ingest bundle.) |
| **ECSS standards (ESA/European space)** | Free download from ecss.nl but © ESA; "No ECSS document may be reproduced in any form without the explicit consent of ESA" (ECSS-P-00C §5.8). A pack is reproduction + derivative work. Carried from the exemplar vetting. (programme research 2026-09-24, docs/superpowers ingest bundle.) |
| **Def Stan documents (UK defence standards)** | Case-by-case: Crown copyright; downloads free of charge but registration-gated via DSTAN / StanMIS. **Def Stan 00-051 recorded exclusion (2026-11-22, WI-4 / Task 3):** Step 0 cover identity not obtained. Public probes: GOV.UK search API exact query "Def Stan 00-051" and publication filter "00-051" both returned 0 hits; GOV.UK guidance page "UK Defence Standardization" points operators to DStan/StanMIS only; DSTAN site root and Defence Standards Index path `/toolset/ListOfStandardSeries.html` return Defence Gateway SAML/OAuth login form (no public cover); StanMIS Public login page states site no longer updated and requires credentials, no cover download without account. No credentials available. Cover title, publisher, version, designation, and licence statement **not recorded** (not invented). Step 1 `vet_source.py` not run (no cover licence statement). Outcome: **recorded exclusion, no pack directory, no signpost** (`def-stan-00-051` and `def-stan-00-051-signpost` both absent). Reason: unreachable cover / registration-gated, no credentials. Cut continues without pack; does not block release slice. Re-open only if a registered DSTAN/StanMIS user records cover facts and licence statement here. If OGL v3.0 on cover → Tier 2 candidate; if MOD-consent/no-reproduction → stays Excluded. (programme research 2026-09-24; unreachable-cover re-check 2026-11-22.) |
| **ISO 45001 text quoted in JSP 815 Annex F** (occupational health and safety management systems standard text reproduced inside the JSP) | Third-party ISO material outside the Open Government Licence; not Crown copyright under OGL. Hard stop for pack content. (uk-defence sector build 2026-09-25, docs/superpowers/specs/2026-09-25-uk-defence-sector-repo.md.) |
| **IMO conventions and class-society rules** (e.g. SOLAS, MARPOL, classification society rule sets) | Paywalled or unclear reuse terms; no redistribution/derivative grant identified. (programme research 2026-09-24, docs/superpowers ingest bundle.) |
| **OMG formal specifications** (UML, SysML, BPMN, UAF, CORBA, MOF, XMI, OCL, DDS…) | OMG Specification License public grant is informational-use-only: the spec "will not be copied or posted on any network computer … or … transferred for commercial purposes" and "no modifications are made to this specification." A hosted, transformed pack breaches both. Cite + link to the OMG download; never package. Carried from the exemplar vetting. |

> If you are licensed to read one of these (e.g. an employer's standards seat), that
> licence is **yours**, not the repo's. Building a pack from it for
> your own private use may be fine; **publishing that pack here is not.** Keep
> source-restricted packs in a private/local skills directory, never in this repo.

**Not yet vetted:** ISO 14971, IEC 62304, ISO/IEC 42001. A sector build adds these rows
only after its own research pass records licence status.

---

## Per-document capture (industry)

Sector sources that allow reuse often attach conditions per document. Before packaging,
record the required capture in the pack:

| Source family | Capture rule |
|---|---|
| **OGL v3** (e.g. gov.uk publications) | Forward attribution; source link inside the pack |
| **EU MDCG guidance** | Reuse with attribution |
| **EASA documents** | Per-document reuse confirmation before packaging |
| **UK DEF-STAN** | Per-document licence statement before packaging |

For industry families in this table, the per-document capture rule (including the OGL source-acknowledgement link inside the pack) overrides the general link policy for those sources.

## Blocking checklists

- **UNECE R155 / R156**: availability re-verification is required before any automotive
  signpost row depends on it.

## Cleared families (programme research 2026-09-24)

tier-1 US federal publisher works cleared for sector use (FDA, NHTSA, NRC, FAA orders); tier-2 gov.uk OGL JSPs, per-document capture.

| Source set | Basis |
|---|---|
| **JSP 815 Defence Safety Management System V1.3** (Framework; Direction and Guidance including Elements 1-12 and Annexes A-G; Annex H V1.2). Attachment set: 21 rows (Framework, Direction and Guidance body, Elements 1-12, Annexes A-G and H). Annex G Assurance Toolkit V1.3 spreadsheet folded into jsp-815 as ch11 on 2026-11-22. INPUT_PATHS: C:/Users/gower/AppData/Local/Temp/jsp815-annex-g-469/20260901_JSP815_Annex_G_Assurance_Toolkit_V1.3_O.ods. Title: JSP 815 - Annex G: Assurance Toolkit v1.3. Publisher: Ministry of Defence (Directorate of Defence Safety and Support). Licence statement (GOV.UK Volume 2 publication page hosting the attachment, fetched 2026-11-22): "All content is available under the Open Government Licence v3.0, except where otherwise stated". vet_source.py --json: excluded false, recommended_mode pack (OGL Tier 2 under this rubric). | Crown copyright under Open Government Licence v3.0. Cleared Tier 2 for the jsp-815 pack; capture per the OGL per-document row (source links inside packs/jsp-815/LICENSE). Exclusion remaining: ISO 45001 text quoted in Annex F (third-party, outside OGL). (uk-defence sector build 2026-09-25; Annex G fold-in 2026-11-22.) |
| **JSP 375 Management of Health and Safety in Defence V1.7 Feb 2025** (Directive & Guidance; Volume 1 arrangements chapters; Volume 3 high-risk estate activities). INPUT_PATHS: local temp dir AppData/Local/Temp/jsp-375-816-src/jsp-375/ (main chapter PDFs; not committed). Title: JSP 375 Management of Health and Safety in Defence Directive & Guidance. Publisher: Ministry of Defence (Director Defence Safety). Version: V1.7 06 February 2025 (Directive). Licence statement (GOV.UK publication/collection page footers, fetched 2026-11-22): "All content is available under the Open Government Licence v3.0, except where otherwise stated". vet_source.py --json: excluded false, recommended_mode pack (programme Tier 2 OGL). Multi-volume handbook under one designation JSP 375 (one pack). Separate from JSP 816. | Crown copyright under Open Government Licence v3.0. Cleared Tier 2 for the jsp-375 pack; capture per the OGL per-document row (source links inside packs/jsp-375/LICENSE). Forms cited by role only. (uk-defence elaboration 2026-11-22, WI-5 / Task 4.) |
| **JSP 816 Defence Environmental Management System V1.2 Dec 24** (Framework; Elements 1-12 V2.1 Dec 24; Element 12 Annex A toolkit). INPUT_PATHS: local temp dir AppData/Local/Temp/jsp-375-816-src/jsp-816/ (13 PDFs + Annex A ODS/XLSX; not committed). Title: JSP 816 Defence Environmental Management System (EMS) Framework. Publisher: Ministry of Defence (Director Climate Change and Environment). Licence statement (GOV.UK publication page footer, fetched 2026-11-22): "All content is available under the Open Government Licence v3.0, except where otherwise stated". Cover version stamp V1.2 Dec 24. vet_source.py --json: excluded false, recommended_mode pack (programme Tier 2 OGL; tool may false-label tier 1 on ministry strings). Separate designation from JSP 375 (two packs). | Crown copyright under Open Government Licence v3.0. Cleared Tier 2 for the jsp-816 pack; capture per the OGL per-document row (source links inside packs/jsp-816/LICENSE). ISO 14001 alignment claim only; no ISO text. (uk-defence elaboration 2026-11-22, WI-5 / Task 4.) |

Sector builds start from this explicit allowlist; anything not listed still goes through
the tiers above.

---

## Carrying conditions forward

When a source is Tier 2, the pack inherits its obligations:

- **Attribution (BY)**: `PACK.yaml` records title, author/publisher, version, URL; the
  pack `LICENSE` file reproduces the source notice.
- **Share-alike (SA)**: the pack's *content* is released under the same licence as the
  source (not the repo's MPL-2.0). State this in the pack `LICENSE`.
- **Non-commercial (NC)**: the pack is flagged `commercial_use: false` in `PACK.yaml`.
  The repo tooling (MPL-2.0) is separate from pack *content* licences.
- **Trademark / no-endorsement**: do not imply the source's authors endorse the pack;
  do not use a trademarked spec name on a transformed work (OMG rule).

The repository tooling and scaffolding are MPL-2.0. **Pack content licences are independent
and per-pack**: a pack folder always contains its own `LICENSE`.

---

## The vetting checklist (run before opening a pack PR)

1. [ ] Identified the exact source document, version, and publisher. (Read the source's
   own licence to vet it; the source URL is used for vetting only, never published.)
2. [ ] Found the **licence statement** in the source itself (not a third-party claim).
3. [ ] Assigned a tier (1 / 2 / 3) with the licence named.
4. [ ] Source is **not** on the Excluded list.
5. [ ] If Tier 2: NC / SA / BY / trademark conditions recorded in `PACK.yaml`.
6. [ ] If Tier 3: written justification present.
7. [ ] Pack folder contains a `LICENSE` reproducing the source's terms.
8. [ ] `PACK.yaml` `title`, `publisher`, `license`, `license_tier`, `commercial_use`
   filled: textual attribution, **no source-material URL published** (see LICENSING.md).

CI enforces 4, 7, and 8 mechanically (`tooling/validate_pack.py`). Tiers 1–3 judgement
is human and reviewed on the PR.

> **Link policy.** Source-material URLs are recorded during vetting but are **not**
> published anywhere in a pack or the docs. Attribution travels as text (title +
> publisher + version + licence) plus the licence-deed link, which the licences accept.
> See [LICENSING.md](LICENSING.md) §4.
