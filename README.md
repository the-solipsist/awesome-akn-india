# Awesome Akoma Ntoso & Open Legal XML (India) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **Akoma Ntoso (AKN / OASIS LegalDocML)** corpora, converters, open legislative and judicial datasets, specifications, and international reference stacks relevant to **Indian legislation and case law**.

> **OASIS Conformance Quick Reference:** Official [OASIS Akoma Ntoso Version 1.0 (3.0)](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part2-specs/akn-core-v1.0-os-part2-specs.html) defines **two normative conformance levels**:
> - **Level 1**: Valid against `akomantoso30.xsd` (`http://docs.oasis-open.org/legaldocml/ns/akn/3.0`).
> - **Level 2**: Level 1 + [Akoma Ntoso Naming Convention v1.0](https://docs.oasis-open.org/legaldocml/akn-nc/v1.0/akn-nc-v1.0.html) (`eId`/`wId`, `FRBRuri`/`FRBRthis` with `!main`, and `href`/`src` with `~` for external element fragments).
> - **Non-normative Sublevels A–D** (Part 1, §7): **A** basic FRBR/publication metadata, **B** normative `href` references, **C** advanced metadata (`<lifecycle>`, `<analysis>`, `<workflow>`, `<references>`), **D** semantic inline elements (`<term>`, `<def>`, `<ins>`, `<del>`, etc.).

## Contents

- [Indian Akoma Ntoso Corpora & Portals](#indian-akoma-ntoso-corpora--portals)
- [Indian AKN Converters & Tooling](#indian-akn-converters--tooling)
- [Structured Non-AKN Indian Legal Datasets](#structured-non-akn-indian-legal-datasets)
- [Bulk Judgment Data Sources](#bulk-judgment-data-sources)
- [Indian Judicial Data Projects, Catalogs & Standards](#indian-judicial-data-projects-catalogs--standards)
- [Comparison Matrix (Indian AKN Sources)](#comparison-matrix-indian-akn-sources)
- [International AKN Reference Stacks & Standards](#international-akn-reference-stacks--standards)
- [Upstream Official Indian Portals](#upstream-official-indian-portals)

---

## Indian Akoma Ntoso Corpora & Portals

- **[IndianKanoon Laws (`laws.indiankanoon.org`)](https://laws.indiankanoon.org/)** — Hosted instance of Laws.Africa's Indigo platform for Indian legislation. Currently the largest Indian AKN 3.0 corpus: **62 localities** including `in-union` (~4,193 Central Acts/Rules), all States & UTs, historical Presidencies/Provinces (`in-british`, `in-bengal`, `in-bom`, `in-mad`), and regulators (`in-rbi`, `in-sebi`, `in-trai`, `in-irdai`, `in-fssai`, `in-eci`, `in-bis`, `in-cbfc`), plus the Constitution of India and 106 Constitutional Amendment Acts under `/places/in`.
  - *Notes:* Uses `/akn/in-union/act/<year>/<num>` and `<attachments>` for Schedules (`!schedule_N`). Session-authenticated XML export at `/api/documents/<id>.xml`; `/api/v2/akn/...` requires admin-enabled API permissions. Emits year-only `FRBRdate` (`"2023"`), which needs normalization to `YYYY-MM-DD` for strict Level 1 XSD validation; minimal `<term>`/`<def>` semantic markup.
- **[Nyaykosh ("Law as Code") — NeGD / MeitY, Govt. of India](https://lawascode.negd.in/)** — Official Government of India digital initiative listing a handful of Central Acts with citizen-friendly reads, **Akoma Ntoso 3.0 XML**, and unauthenticated **REST JSON APIs** (`/laac-api/v1/laws`, `/laac-api/v1/laws/<slug>/xml`, `/penalties`, `/provisions/<n>`), plus an interactive Compliance Simulator.
  - *Coverage (as of Dec 2026):* Only 4 Acts — DPDP Act 2023 (44 secs), IT Act 2000 (125 secs), Aadhaar Act 2016 (69 secs), and Promotion and Regulation of Online Gaming Act 2025 (20 secs).
  - *⚠️ Data quality warning (as of Dec 2026):* **It does not currently contain actual statutory law text.** The XML/JSON provision "text" consists of summary/paraphrase excerpts rather than Gazette-verbatim provisions, so it is **not usable as an authoritative law corpus or as a source for AKN conversion**. The XML also omits required `akomantoso30.xsd` metadata (`identification/@source`, `FRBRthis`, `FRBRuri`, `FRBRExpression`, `FRBRManifestation`). Treat it only as a demo/API-schema reference until full official text is published.
- **[`nyaayaIN/laws-of-india`](https://github.com/nyaayaIN/laws-of-india)** — Open-source GitHub corpus of **1,540 Indian Central and State laws** in **Akoma Ntoso 2.0 XML** (`http://www.akomantoso.org/2.0`), created by Vidhi Centre for Legal Policy's Nyaaya initiative using Laws.Africa's `slaw` toolchain.
  - *Status:* Unmaintained (last pushed `2019-01-28`; Nyaaya has since folded), 39 stars. Still valuable as a historical reference and the origin of the `/in-union/act/<year>/<num>` convention used by `laws.indiankanoon.org`.

---

## Indian AKN Converters & Tooling

- **[`Schematise-Lex-Data-Analysis/akoma-markup`](https://github.com/Schematise-Lex-Data-Analysis/akoma-markup)** *(AGPL-3.0, active 2026)* — LLM-enabled Python CLI/library (`akoma-markup`) that converts Indian law PDFs into Indigo/Akoma Ntoso markup (Azure OpenAI/Inference provider). Part of the [Schematise-Lex-Data-Analysis](https://github.com/Schematise-Lex-Data-Analysis) org, which also maintains [`ICAT`](https://github.com/Schematise-Lex-Data-Analysis/ICAT) (contractual clause extraction from Indian adjudicated texts) and [`lex-liberalis`](https://github.com/Schematise-Lex-Data-Analysis/lex-liberalis) (Semantra fork for Indian court judgments).

---

## Structured Non-AKN Indian Legal Datasets

Useful as clean upstream sources or cross-checks when generating Akoma Ntoso XML:

- **[`kanoonhq/open-laws`](https://huggingface.co/datasets/kanoonhq/open-laws)** *(Hugging Face)* — Open Indian legislation dataset (`indian_central_acts_complete.jsonl.gz` / Parquet) with structured Central Acts, sections, footnotes, and criminal law mappings.
- **[`vaquill/open-india-law`](https://huggingface.co/datasets/vaquill/open-india-law)** *(Hugging Face / Open India Law Data License 1.0)* — Structured Indian primary law built from official sources: 12.85M Supreme Court and High Court judgments (1950–2025), 813K tribunal/regulator matters, 22.3K enactments, and 1.1M individually searchable sections; published as Parquet plus scrapers. Judgment rows are text chunks grouped by `case_id`; district courts are not included. See the judgment section below and check the license terms for redistribution restrictions.
- **[`dotzcode/All_Indian_Acts_dataset_v2`](https://huggingface.co/datasets/dotzcode/All_Indian_Acts_dataset_v2)** *(Hugging Face)* — Cleaned Indian Acts and section-level text updated through 2024–2025.
- **[OpenNYAI](https://github.com/OpenNyAI/Opennyai)** — Open-source NLP toolkit for Indian court judgments (legal NER, rhetorical role segmentation, extractive summarization); pairs well with AKN `<judgment>` enrichment. Associated datasets include [`opennyaiorg/InJudgements_dataset`](https://huggingface.co/datasets/opennyaiorg/InJudgements_dataset) (most-cited judgment sample, 1950–2017) and [`opennyaiorg/InLegalNER`](https://huggingface.co/datasets/opennyaiorg/InLegalNER) (legal NER annotations).

---

## Bulk Judgment Data Sources

Primary bulk corpora, programmatic APIs, and annotated research datasets for Indian court judgments. None of the large-scale corpora ship AKN XML natively; they are useful as source PDFs, structured metadata, and text for generating or enriching AKN `<judgment>` documents.

- **[Indian Supreme Court Judgments — Dattam Labs (AWS Open Data)](https://registry.opendata.aws/indian-supreme-court-judgments)** *(CC-BY-4.0, bi-monthly)* — Public S3 bucket `s3://indian-supreme-court-judgments` (`ap-south-1`; no AWS account needed with `--no-sign-request`). ~35K Supreme Court judgments (1950–present) in English plus some regional-language versions, with raw JSON and Parquet metadata (title, parties, judges, citation, `case_id`, CNR, decision date, disposal nature, court, `nc_display`, etc.) and yearly tar archives; ~52 GB total. Prefer `data/tar/` and `metadata/parquet/` for bulk sync. Scraper/code: [`vanga/indian-supreme-court-judgments`](https://github.com/vanga/indian-supreme-court-judgments).

- **[Indian High Court Judgments — Dattam Labs (AWS Open Data)](https://registry.opendata.aws/indian-high-court-judgments)** *(CC-BY-4.0; daily scraper sync, quarterly registry refresh)* — Public S3 bucket `s3://indian-high-court-judgments` (`ap-south-1`; `--no-sign-request`). 25 High Courts, ~19.4M judgments (~1.43 TiB of tar archives), scraped from `judgments.ecourts.gov.in`; per-year PDF tars plus metadata Parquet. Mobile-backfill rows add `metadata/parquet_case_details/`, a CNR-level dimension table with acts/sections, hearing history, linked cases, and advocates. Treat `(cnr, decision_date, order_number)` as the cross-source identity. Scraper/code: [`vanga/indian-high-court-judgments`](https://github.com/vanga/indian-high-court-judgments).

- **[Indian District Court Judgments (WIP) — `vanga/indian-district-court-judgments`](https://github.com/vanga/indian-district-court-judgments)** *(MIT)* — Scraper and tar/Parquet layout for district-court orders across 36 States/UTs (~700+ districts, 3,567 court complexes), organized by year/state/district/complex. *Status:* work in progress; data currently lands in a test bucket (`s3://indian-district-court-judgments-test/`) and is not yet listed in the AWS Open Data registry.

- **[IndianKanoon API](https://api.indiankanoon.org/)** *(paid, usage-based)* — Broadest programmatic index of Indian case law (30M+ judgments and orders across the Supreme Court, High Courts, district courts, and tribunals). REST endpoints `/search/`, `/doc/`, `/origdoc/`, `/docfragment/`, `/docmeta/`; JSON or XML; API-token or public-key HMAC auth. Per-request pricing (₹0.02–₹0.50; ₹10,000/month free credit for verified non-commercial use). Python/Java clients: [`sushant354/IKAPI`](https://github.com/sushant354/IKAPI). Not a bulk dump; best for gap-filling and full-text search.

- **[IL-TUR / ILDC — Exploration Lab, IIT Delhi](https://huggingface.co/datasets/Exploration-Lab/IL-TUR)** *(CC-BY-NC-SA-4.0, gated)* — Research benchmark suite built on Indian judgments, distributed as Hugging Face datasets/Parquet with task annotations: ILDC/CJPE (~34K Supreme Court judgments), BAIL (~176K Hindi district-court bail orders), LSI (~66K SC/HC judgments), PCR (~8K SC judgments), SUMM (~7.1K SC judgments with summaries), RR, and L-NER. Useful for AKN `<judgment>` semantic enrichment and evaluation; not a raw bulk corpus.

- **[`vaquill/open-india-law`](https://huggingface.co/datasets/vaquill/open-india-law)** *(Open India Law Data License 1.0 as of Dec 2026)* — Normalized text/chunk layer over the official sources: 12.85M Supreme Court and High Court judgments (1950–2025), 813K tribunal/regulator matters, and legislation, with 32.6M judgment chunks (~53.6 GB) in Parquet plus Qdrant vector snapshots and public scrapers. Group by `case_id` and order by `chunk_index` to reassemble judgments. The license restricts competing data products and bulk republication; underlying judgment PDFs remain on the AWS buckets above.

- **[`overthelex/indian-court-decisions`](https://huggingface.co/datasets/overthelex/indian-court-decisions)** *(CC-BY-4.0)* — Hugging Face mirror/derivative of the Dattam Labs AWS corpus: ~14.6M Supreme Court and High Court decisions (1950–2026) with full text, metadata, outcome labels, and pre-split train/validation/test partitions. Convenient for ML pipelines; attribute the upstream eCourts/Dattam Labs source.

- **[Development Data Lab Judicial Data Portal](https://www.devdatalab.org/judicial-data)** *(CC-BY-NC-SA-4.0; commercial use requires a separate license)* — Public dataset of ~81M district and taluka court cases (2010–2018) scraped from eCourts, with case-level filing/registration/hearing/decision dates, parties, acts and sections, disposition, judge metadata, and anonymized gender labels. Data and metadata are distributed via Dropbox/Google Sheets; built for the [judicial bias study](https://doi.org/10.1162/rest_a_01569) (5M criminal cases analyzed). Case-level metadata and outcomes, not full judgment text.

- **[DAKSH High Court Data Portal](https://www.dakshindia.org/daksh-high-court-data/)** — DAKSH's case- and hearing-level database built from eCourts, NJDG, and High Court cause lists. Public dashboards at [`database.dakshindia.org`](https://database.dakshindia.org/) cover writ, bail, POCSO, juvenile justice, domestic violence, and tax cases; underlying data is available via login/request at [`kp.dakshindia.org`](https://kp.dakshindia.org/login), with a published subset from six High Courts over a 10-year period (non-commercial; contact `info@dakshindia.org`). Structured case/hearing records rather than judgment PDFs.

- **[eCourts Judgment Search (`judgments.ecourts.gov.in`)](https://judgments.ecourts.gov.in/pdfsearch/)** — Official eCommittee/NIC portal for searching and downloading High Court and e-SCR (Supreme Court) judgments and orders. CAPTCHA-protected with no official bulk API; scrape responsibly with low concurrency, or use the Dattam Labs AWS mirrors above. Tooling: [`bharat-courts`](https://github.com/iamshouvikmitra/bharat-courts) (MIT; async SDK, archive + live portal clients, optional CAPTCHA solvers).

---

## Indian Judicial Data Projects, Catalogs & Standards

Community projects, data catalogs, and standards efforts that cut across courts, tribunals, and case-level judicial data:

- **[Judicial Data Collaborative (JDC)](https://judicialdatacollaborative.in/)** — Collaborative of researchers, technologists, practitioners, and institutions (DAKSH, OpenNyAI, CivicDataLab, Justice Hub, Vidhi, XKDR, NLUO, and others) working on accessibility, quality, and reliability of Indian judicial data. Maintains the [Data Project Explorer](https://judicialdatacollaborative.in/data-project-explorer/) catalog of Indian judicial-data reports, portals, and datasets; the [Justice Definitions Wiki](https://jdc-definitions.wikibase.wiki/wiki/The_Justice_Definitions_Project); a comparative data-quality assessment of High Court and tribunal websites; and the [Alliance for Indian Legal Ontology and Standards](https://judicialdatacollaborative.in/ontology-development/) (SALI-based legal ontologies for India).

- **[Justice Hub](https://justicehub.in/)** *(CivicDataLab + Agami)* — Open-source CKAN-based platform for Indian legal and justice datasets, crowdsourced from researchers and organizations. Hosts or indexes datasets and initiatives such as [KHOJ](https://justicehub.in/initiatives/khoj-india) (profile data for 1,700+ High Court judges appointed 1993–2021 across 43 variables), [Budgets for Justice](https://budgets.justicehub.in/), cause-list/court data, and the Zombie Tracker; exposes dataset metadata via a [CKAN API](https://docs.justicehub.in/).

- **[Open Justice India](https://openjustice-in.github.io/)** — Community project aiming to publish Indian court judgments/orders, case data, and cause lists across Supreme Court, High Courts, and district courts as periodic bulk releases (Common Crawl-style). Currently maintains the open-source [`ecourts`](https://github.com/openjustice-in/ecourts) Python scraper library ([PyPI](https://pypi.org/project/ecourts/)); no large published corpus yet.

- **[CourtsDaily](https://courtsdaily.info/)** *(Litanalytics Pvt. Ltd.; commercial platform, not open data)* — Search and case-tracking platform indexing Indian court/tribunal orders, hearings, and case metadata. Its [coverage page](https://courtsdaily.info/coverage) reports 9.36M cases, 42.2M order records, and 37.3M PDF records (as of 18 Dec 2026), with searchable ranges including Bombay HC (2017–), Delhi HC (2020–), Supreme Court (2019–), NCLT (2018–), NCLAT (2021–), and consumer commissions (2019–); earlier records are partial. Useful for case discovery, timelines, and research queries, but **not a bulk-open source**: access is subscription/limited-licence, no open bulk download/API is advertised, and `robots.txt` disallows AI-training crawlers and scraping.

---

## Comparison Matrix (Indian AKN Sources)

| Source | AKN Version | Coverage | Open API / Download | Strict XSD Level 1? | Semantic Markup (`<term>`/`<def>`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[laws.indiankanoon.org](https://laws.indiankanoon.org/)** | AKN 3.0 (Indigo) | ~4,193 `in-union` works + 62 localities + Constitution | Login required (`/api/documents/<id>.xml`; v2 API needs permission) | No (`FRBRdate` year-only) | Minimal (`<ref>` in some Acts, `0` `<term>`) | Active (2026) |
| **[Nyaykosh](https://lawascode.negd.in/)** | AKN 3.0 (partial) | 4 Central Acts — **summaries/excerpts only, no full statutory text** | Open REST JSON + XML (`/laac-api/v1/laws`) | No (incomplete `<meta>`) | No (summary excerpts) | Active (2026, GoI/NeGD) — demo-quality only, not usable as law corpus |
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
- **[eCourts Services — High Courts (`hcservices.ecourts.gov.in`)](https://hcservices.ecourts.gov.in/hcservices/main.php)** — Unified eCourts case-status and services portal for Indian High Courts (launched in Phase II). Search by 16-digit CNR, case number, filing number, party or advocate name, FIR number/police station, or Act; case records expose 30+ fields including case type, filing/registration/e-filing dates, first/next hearing dates, stage, court/judge designation, disposal nature/date, parties and advocates, Acts/sections, FIR details, past hearing history, transfer history, and downloadable orders/judgments. *Notes:* CAPTCHA-protected and per-case; no official bulk API. Data is entered by court staff into the Case Information System (CIS); see the data-quality caveats below. For order/judgment search specifically, see [eCourts Judgment Search](https://judgments.ecourts.gov.in/pdfsearch/).
- **[NJDG — National Judicial Data Grid (v3)](https://njdg.ecourts.gov.in/njdg_v3/)** — Official, daily-updated dashboard of aggregate pendency, filings, and disposals for district/subordinate courts, High Courts, and the Supreme Court, filterable by state, district, court/bench, case type, and age bucket. High Courts were added in July 2020 and all court levels were included in phases. *Notes:* summary statistics only (no case-level records or judgment text) and no official bulk API. Counts follow administrative CIS categories and can overstate disputes because main cases and sub-cases/interlocutory applications are counted together, with duplicate records also reported. Best used for macro monitoring, paired with case-level or full-text datasets above for research.

> **eCourts data-quality caveats:** The eCourts/NJDG ecosystem (Phase III: ~300M pending/disposed cases and ~400M orders/judgments) is the broadest public source of Indian case data, but raw fields need normalization and validation before quantitative analysis or AKN conversion. Known issues documented by [Data for India, *Using India's e-courts data to answer questions around access to justice*](https://www.dataforindia.com/e-courts-data/) (Ameya Bokil, Dec 2026) include: ~25% of sampled cases tagged only with a procedural law (CrPC/CPC); inconsistent Act/section spellings (e.g., 220 variants of the Indian Penal Code, 58 of the Arbitration and Conciliation Act, 21 of the Negotiable Instruments Act); case-type mismatch (844 raw case types vs 31 on NJDG); 4,000+ distinct "nature of disposal" descriptions; mislabelled cases (e.g., Registration of Births and Deaths Act vs NI Act s.138; PIT-NDPS vs Immoral Traffic Act); and main-case/sub-case inflation (XKDR estimated only ~60% of Bombay High Court "cases" filed 2017–2024 were main cases).

---

## License

To the extent possible under law, this curated list is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
