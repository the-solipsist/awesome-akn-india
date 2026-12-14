# Awesome Akoma Ntoso & Open Legal XML (India) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **Akoma Ntoso (AKN / OASIS LegalDocML)** corpora, converters, open legislative datasets, specifications, and international reference stacks relevant to **Indian legislation and case law**.

> **OASIS Conformance Quick Reference:** Official [OASIS Akoma Ntoso Version 1.0 (3.0)](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/akn-core-v1.0-os-part2-specs.html) defines **two normative conformance levels**:
> - **Level 1**: Valid against `akomantoso30.xsd` (`http://docs.oasis-open.org/legaldocml/ns/akn/3.0`).
> - **Level 2**: Level 1 + [Akoma Ntoso Naming Convention v1.0](https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/akn-nc-v1.0.html) (`eId`/`wId`, `FRBRuri`/`FRBRthis` with `!main`, and `href`/`src` with `~` for external element fragments).
> - **Non-normative Sublevels A–D** (Part 1, §7): **A** basic FRBR/publication metadata, **B** normative `href` references, **C** advanced metadata (`<lifecycle>`, `<analysis>`, `<workflow>`, `<references>`), **D** semantic inline elements (`<term>`, `<def>`, `<ins>`, `<del>`, etc.).

## Contents

- [Indian Akoma Ntoso Corpora & Portals](#indian-akoma-ntoso-corpora--portals)
- [Indian AKN Converters & Tooling](#indian-akn-converters--tooling)
- [Structured Non-AKN Indian Legal Datasets](#structured-non-akn-indian-legal-datasets)
- [Comparison Matrix (Indian AKN Sources)](#comparison-matrix-indian-akn-sources)
- [International AKN Reference Stacks & Standards](#international-akn-reference-stacks--standards)
- [Upstream Official Indian Portals](#upstream-official-indian-portals)

---

## Indian Akoma Ntoso Corpora & Portals

- **[IndianKanoon Laws (`laws.indiankanoon.org`)](https://laws.indiankanoon.org/)** — Hosted instance of Laws.Africa's Indigo platform for Indian legislation. Currently the largest Indian AKN 3.0 corpus: **62 localities** including `in-union` (~4,193 Central Acts/Rules), all States & UTs, historical Presidencies/Provinces (`in-british`, `in-bengal`, `in-bom`, `in-mad`), and regulators (`in-rbi`, `in-sebi`, `in-trai`, `in-irdai`, `in-fssai`, `in-eci`, `in-bis`, `in-cbfc`), plus the Constitution of India and 106 Constitutional Amendment Acts under `/places/in`.
  - *Notes:* Uses `/akn/in-union/act/<year>/<num>` and `<attachments>` for Schedules (`!schedule_N`). Session-authenticated XML export at `/api/documents/<id>.xml`; `/api/v2/akn/...` requires admin-enabled API permissions. Emits year-only `FRBRdate` (`"2023"`), which needs normalization to `YYYY-MM-DD` for strict Level 1 XSD validation; minimal `<term>`/`<def>` semantic markup.
- **[Nyaykosh ("Law as Code") — NeGD / MeitY, Govt. of India](https://lawascode.negd.in/)** — Official Government of India digital initiative delivering Indian Central Acts in four formats: citizen-friendly reads, official PDFs, **Akoma Ntoso 3.0 XML**, and unauthenticated **REST JSON APIs** (`/laac-api/v1/laws`, `/laac-api/v1/laws/<slug>/xml`, `/penalties`, `/provisions/<n>`), plus an interactive Compliance Simulator.
  - *Coverage (as of Dec 2026):* 4 Acts — DPDP Act 2023 (44 secs), IT Act 2000 (125 secs), Aadhaar Act 2016 (69 secs), and Promotion and Regulation of Online Gaming Act 2025 (20 secs).
  - *Notes:* Open API with no key required for reads. Current XML export omits required `akomantoso30.xsd` metadata (`identification/@source`, `FRBRthis`, `FRBRuri`, `FRBRExpression`, `FRBRManifestation`) and carries summary/provision excerpts rather than full Gazette verbatim text.
- **[`nyaayaIN/laws-of-india`](https://github.com/nyaayaIN/laws-of-india)** — Open-source GitHub corpus of **1,540 Indian Central and State laws** in **Akoma Ntoso 2.0 XML** (`http://www.akomantoso.org/2.0`), created by Vidhi Centre for Legal Policy's Nyaaya initiative using Laws.Africa's `slaw` toolchain.
  - *Status:* Unmaintained (last pushed `2019-01-28`; Nyaaya has since folded), 39 stars. Still valuable as a historical reference and the origin of the `/in-union/act/<year>/<num>` convention used by `laws.indiankanoon.org`.

---

## Indian AKN Converters & Tooling

- **[`Schematise-Lex-Data-Analysis/akoma-markup`](https://github.com/Schematise-Lex-Data-Analysis/akoma-markup)** *(AGPL-3.0, active 2026)* — LLM-enabled Python CLI/library (`akoma-markup`) that converts Indian law PDFs into Indigo/Akoma Ntoso markup (Azure OpenAI/Inference provider). Part of the [Schematise-Lex-Data-Analysis](https://github.com/Schematise-Lex-Data-Analysis) org, which also maintains [`ICAT`](https://github.com/Schematise-Lex-Data-Analysis/ICAT) (contractual clause extraction from Indian adjudicated texts) and [`lex-liberalis`](https://github.com/Schematise-Lex-Data-Analysis/lex-liberalis) (Semantra fork for Indian court judgments).

---

## Structured Non-AKN Indian Legal Datasets

Useful as clean upstream sources or cross-checks when generating Akoma Ntoso XML:

- **[`kanoonhq/open-laws`](https://huggingface.co/datasets/kanoonhq/open-laws)** *(Hugging Face)* — Open Indian legislation dataset (`indian_central_acts_complete.jsonl.gz` / Parquet) with structured Central Acts, sections, footnotes, and criminal law mappings.
- **[`Vaquill-AI/open-india-law`](https://huggingface.co/datasets/Vaquill-AI/open-india-law)** *(Hugging Face / AWS Open Data)* — Large-scale structured Indian primary law covering India Code statutes plus 35,000+ Supreme Court of India and High Court judgments with e-SCR metadata and neutral citations.
- **[`dotzcode/All_Indian_Acts_dataset_v2`](https://huggingface.co/datasets/dotzcode/All_Indian_Acts_dataset_v2)** *(Hugging Face)* — Cleaned Indian Acts and section-level text updated through 2024–2025.
- **[OpenNYAI](https://github.com/OpenNyAI/Opennyai)** — Open-source NLP toolkit for Indian court judgments (legal NER, rhetorical role segmentation, extractive summarization); pairs well with AKN `<judgment>` enrichment.

---

## Comparison Matrix (Indian AKN Sources)

| Source | AKN Version | Coverage | Open API / Download | Strict XSD Level 1? | Semantic Markup (`<term>`/`<def>`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[laws.indiankanoon.org](https://laws.indiankanoon.org/)** | AKN 3.0 (Indigo) | ~4,193 `in-union` works + 62 localities + Constitution | Login required (`/api/documents/<id>.xml`; v2 API needs permission) | No (`FRBRdate` year-only) | Minimal (`<ref>` in some Acts, `0` `<term>`) | Active (2026) |
| **[Nyaykosh](https://lawascode.negd.in/)** | AKN 3.0 (partial) | 4 Central Acts (IT, Aadhaar, DPDP, Online Gaming) | Open REST JSON + XML (`/laac-api/v1/laws`) | No (incomplete `<meta>`) | Separate JSON penalties/simulator | Active (2026, GoI/NeGD) |
| **[nyaayaIN/laws-of-india](https://github.com/nyaayaIN/laws-of-india)** | AKN 2.0 (Slaw) | 1,540 Central & State Acts | Public GitHub repo | AKN 2.0 only | Minimal | Inactive (last push 2019; Nyaaya folded) |
| **[Schematise `akoma-markup`](https://github.com/Schematise-Lex-Data-Analysis/akoma-markup)** | Indigo / AKN markup | Converter (PDF → markup) | Public GitHub repo (AGPL-3.0) | Outputs Indigo markup | Structural | Active (2026) |

---

## International AKN Reference Stacks & Standards

- **[OASIS LegalDocML / Akoma Ntoso 1.0 (3.0)](https://github.com/oasis-open/legaldocml-akomantoso)** — Official XSD schemas (`akomantoso30.xsd`), Part 1 Vocabulary, Part 2 Specifications, and Akoma Ntoso Naming Convention v1.0.
- **[`cchew/lex-au`](https://github.com/cchew/lex-au)** *(MIT, active 2026)* — Gold-standard reference architecture for parsing Australian Commonwealth legislation into AKN 3.0 XML, featuring **container-scoped definition IDs** (`#term-<slug>--<container_eId>`), deterministic restarted-list `eId` scoping (`lstN`), `structure_version` + `index.json` corpus manifests, strict CI validation gates, and decoupled downstream layers (`lex-au-graph`, `lex-au-search`, `lex-au-explorer`).
- **[`laws-africa/indigo`](https://github.com/laws-africa/indigo)** — Open-source Django + Bluebell Akoma Ntoso 3.0 editorial, consolidation, and publishing platform (powers `laws.indiankanoon.org` and African legal portals).

---

## Upstream Official Indian Portals

- **[India Code](https://www.indiacode.nic.in/)** — Official repository of Central and State Acts (DSpace 9.1 JSON/HTML section API + Gazette PDFs and subordinate rules/notifications).
- **[Sansad (Parliament of India)](https://sansad.in/)** — Official source for introduced, committee-reported, and passed Bills (Lok Sabha & Rajya Sabha).
- **[PRS Legislative Research](https://prsindia.org/)** — Bill tracker, legislative briefs, committee reports, and parliamentary summaries.
- **[e-SCR (Digital Supreme Court Reports)](https://digiscr.sci.gov.in/)** — Official Supreme Court of India judgments with neutral citations (`INSC`).

---

## License

To the extent possible under law, this curated list is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
