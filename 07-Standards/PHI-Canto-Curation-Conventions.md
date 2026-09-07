---
created: 2026-07-15
type: standards
tags: [standards]
project: PHI-Canto
---

# PHI-Canto Curation Conventions (from the team decision log)

**What this is:** durable curation rules the PHI-base/PHI-Canto team settled through
discussion, distilled so phiweaver's drafting and QC logic can follow them. Each rule cites
the issue where it was decided. These are conventions the papers themselves don't state — the
kind of thing a first-time community curator (or an AI draft) gets wrong without being told.

**Provenance:** extracted from the **PHI-base/curation** closed GitHub issue tracker,
collected **2026-07-12**. Issue numbers below (e.g. `#157`) refer to
`https://github.com/PHI-base/curation/issues/<n>`. Where a rule was later folded into the
PHI-Canto manuscript or FAQ, that is noted. Re-verify against the live tracker before treating
any single rule as current — some were reversed at least once before settling.

---

## Scope — what we do and do not curate

- **In scope:** PHI (pathogen–host interaction) phenotype papers, which may include
  single-species phenotypes. (`#115`)
- **Chemistry papers are the exception** — single-species pathogen chemistry phenotypes are
  curated even without a host interaction, but only when the paper contains **lab-engineered
  gene modification** (e.g. amino-acid substitution, overexpression). Focus on pathogenic
  organisms (e.g. *not* *S. cerevisiae*). Keep it Tier-1: the take-home message in the title;
  add more later if needed. (`#115`, `#67`)
- **Do NOT curate — natural-variant-only papers.** Chemistry (or other) papers containing
  *only* natural sequence-variant data are out of scope: there is no engineered change and no
  clear WT control to compare against. (`#115`, `#181`)
- **Do NOT curate — interspecies complementation.** A pathogen genotype cannot contain two
  species, so experiments expressing one species' variant in another (e.g. Mg CYP51 variants
  in *S. cerevisiae*) are not curatable. (`#115`, `#117`)
- **Papers with no gene-specific data are still approved.** Approve the (empty) session so the
  paper isn't re-triaged for curation again; PHI-base 5 is gene-indexed so it simply shows
  nothing. (`#112`)
- **Chemistry paper selection order:** newest papers first (better data, authors reachable),
  working backward — plus the first paper describing each chemical target. (`#115`)

## Evidence codes (GO annotations)

- **TAS (Traceable Author Statement) is enabled for all curators**, not just admins — because
  most PHI-base genes are poorly characterised and no experimental code fits. Prefer an
  experimental code (IDA, etc.) whenever the paper supports one; fall back to TAS otherwise.
  (`#245`)
- **Do NOT use ISS** (Inferred from Sequence or Structural Similarity). It was considered as a
  TAS substitute and **rejected** by the team as too predictive / in-silico in nature; it is
  not enabled in PHI-Canto's GO configuration. (`#246`)
- **TAS requires an explicit author statement, not a UniProt term.** The justification for TAS
  is that the paper's authors state the function *and* it matters to the paper's experimental
  design. The fact that UniProt carries a GO term is **not** grounds for TAS: most UniProt GO
  annotations are pipeline predictions (InterPro2GO and similar, evidence code IEA) with no
  author behind them, so transferring them wholesale would dress a prediction as an author
  statement. The emphasis stays on experimentally verified annotations; TAS is a narrow,
  deliberate exception. (`phi-weaver#8`)
- **No biochemistry ≠ no molecular-function term.** When a paper demonstrates a gene only by
  knockout phenotypes, still annotate:
  - the **molecular function** by TAS, *if* it clears the bar above (e.g. PMID:42089373 —
    succinate dehydrogenase activity `GO:0000104` is the premise of the study, and the authors
    state it outright);
  - the **biological processes the deletions actually demonstrate** by IMP (Inferred from
    Mutant Phenotype) — for the same paper: growth, conidiation, DON production.
  MF-by-TAS and BP-by-IMP are complementary, not alternatives. (`phi-weaver#8`)

## Allele typing

- **`transformant` is decided by ORIGIN, not method.** Use allele type `transformant` when an
  allele is taken from **strain A and introduced into strain B**. A same-strain
  mutate-and-reintroduce is **not** a transformant — use the mutation-based type (deletion,
  amino-acid substitution, …), or `ectopic expression` for random/plasmid integration.
  (`#157`)
- **Transformant naming standard** (`#157`):
  - allele name: `<gene> transformant` (auto-filled by PHI-Canto);
  - allele description: `<strain>-<gene>(<allele>)` — give the AA change if known, but not for
    a plain wild-type transgene;
  - **background field records the endogenous copy's status:** `endogenous <gene> present`,
    `endogenous <gene> absent` (naturally absent in that strain), or `<gene>modified` (changed by
    the researchers). *Third form updated 2026-07-25 from `<gene>delta` — `modified` covers an
    insertion or substitution too, not only a deletion.* See "Strains and cultivars" below for how
    this sits alongside the parent strain in the same field.
- **Deletion + substitution in one allele** → allele type `partial deletion and amino acid
  change`. (`#16`)
- **Remove `overexpression` from an allele when the experiment is not in-host** — with no
  in-host context it can't be compared to normal WT expression. (`#76`)
- **Signal-peptide removal is NOT pushed to background** — considered and rejected; the assay
  is still looking at the (processed) WT protein. (`#77`)

## Naming & data standardisation
> **Provenance:** curator review (Hsin-Yu Chang, 2026-07-15) on PMID:42089373; logged as **L4**
> in `docs/CURATION-LESSONS.md`. Canonical gene-symbol source (UniProtKB gene name vs. strip the
> species prefix) pending clarification.

- **Gene symbol carries no species prefix.** Use the standard symbol — **`SdhA`**, not `FpSdhA`;
  **`TRI1`**, not `FpTRI1`. The species-specific prefix an author adds (`Fp`, `Fg`, …) is dropped
  for the annotated gene symbol.
- **Deletion genotypes use the Δ-suffix** (gene, then delta): **`SdhAΔ`**, not `ΔFpSdhA`. Applies
  to the double mutant (`SdhC1&2Δ`) and complement controls (`SdhC2Δ-C`).
- **Write "Figure" in full**, not "Fig." (whether this extends to other abbreviations, e.g.
  "Table", is pending confirmation).

### Strains and cultivars — wild type only
> **Provenance:** curator ruling (Martin Urban, 2026-07-25) on PMID:9927411, answering the modelling
> question raised when the entry queue gained its strain step (**D19**).

**Only a wild-type genotype carries a strain or cultivar name. A mutant carries none** — a mutant is
named by its **allele**, not by whatever isolate label the paper gives it.

| Paper's label | What it is | Curated as |
|---|---|---|
| `Guy11` | wild-type pathogen | **strain** `Guy11`, genotype wild type |
| `AM25` | deletion mutant | genotype **`abc1-2Δ`** — *no strain name* |
| `TF7-3131` | insertion mutant | genotype **`abc1-1`** — *no strain name* |
| rice `Sariceltic` | wild-type host | **cultivar** `Sariceltic`, genotype wild type |
| `AM30` | insertion mutant in wild-type Guy11 | genotype with **background** `Guy11` — *no strain name* |

**A mutant's parent strain goes in `Background`.** For a mutant derived from wild-type Guy11, `Guy11`
is the **background**, not the strain. So the two fields are complementary and never both set:

| | `Strain` | `Background` |
|---|---|---|
| wild type | the strain / cultivar (`Guy11`, `Sariceltic`) | — |
| mutant | — | the parent wild-type strain (`Guy11`) |

**`Background` carries both facts — resolved 2026-07-25.** It is one field, and it records the
parent strain *and* the endogenous copy's status (the `#157` rule above). Worked on PMID:9927411:

| Genotype | What happened | `Background` |
|---|---|---|
| `AM30` | ectopic vector integration, native gene untouched | `Guy11; endogenous ABC1 present` |
| `AM25` | `ABC1` deleted | `Guy11; endogenous ABC1 absent`\* |
| `TF7-3131` | insertion into `ABC1` | `Guy11; ABC1modified`\* |

\* *All three are now written into the PMID:9927411 draft, which is the reference for this shape.*
Note `<gene>modified` replaced `<gene>delta` in the `#157` vocabulary on the same date, so an
insertion mutant like `TF7-3131` now has a form that fits it.

**A near-isogenic line's parent cultivar is a `background` — ruled 2026-07-26 (Martin Urban).**
A NIL carries an allele, so it follows the mutant rule: **no `strain`**, and its parent cultivar
goes in `background`. That the allele is *natural* rather than engineered makes no difference — the
question the fields answer is whether the genotype is defined by an allele or by an isolate, and a
NIL is defined by its allele. So `tomato 76R (Pto/Pto)` and `76S (pto/pto)` (PMID:1537802) carry
their recurrent parent as a background, not `76R`/`76S` as a strain; a plain cultivar with no
introgressed allele (`soybean cv. Centennial`) stays a wild type with a `strain`.

This matters most on the host side, where **cultivar identity encodes R-gene presence/absence** —
the fact a gene-for-gene curation turns on (see the `gene-for-gene` skill). A NIL entered as its own
cultivar loses the parentage that makes the resistant/susceptible pair comparable.

*Corollary:* a NIL the draft records **without** an allele is the `AM30` shape — a mutant that looks
wild type. `wheat Lr42-NIL` (PMC12313645) is one: its `Lr42` allele is the entire point of the
paper and the draft never captured it.

**Why it matters:** PHI-Canto builds a genotype from a strain plus alleles, so putting `AM25` in the
strain field asserts a strain that does not exist as such, and hides the allele that is the actual
curatable fact. `Background` keeps the parentage without making the mutant look like its own strain.

**Keep the paper's label — in `paper_label`, not in the name (2026-07-26).** Renaming `AM25` to
`abc1-2Δ` is right for Canto and wrong for the reader: the paper's figures and tables are labelled
`AM25`, so a curator handed only the allele name cannot reconcile the row with Table I. The draft
records the isolate label in the genotype's `paper_label`, and the entry queue prints it beside the
name (`abc1-2Δ *(paper: AM25)*`). Nothing is lost by the rename, and free-text fields
(`conditions`, `hold_reason`) keep the paper's labels for the same reason.

**Consequence for drafts:** a genotype carries `strain` when wild type and `background` when a
mutant. The entry queue's table A2 offers strains from wild-type genotypes only — excluding anything
with alleles *or* a background — and its genotype tables carry Canto's `Strain` and `Background`
columns. **A genotype with a background but no allele is flagged `⚠ no allele recorded`**: that is a
mutant whose allele the draft failed to capture, which is exactly what `AM30` was.

## Interaction phenotype — primary term is a measurement; interpretation goes in the extension
> **Provenance:** curator review (Hsin-Yu Chang, 2026-07-15); logged as **L5**.

- The **primary term** of a pathogen–host interaction phenotype must be a **measured / observed**
  phenotype — e.g. `PHIPO:0000365` *decreased pathogen growth within host* (from lesion length /
  disease index / in-host growth).
- An **interpretation** such as "reduced virulence" is **not** the primary term — do **not** use
  `PHIPO:0000015 reduced virulence` as primary. It goes in the **annotation extension**, as the
  relation **`infective_ability`** with a **PHIPO term ID** value (not the bare phrase): e.g.
  `infective_ability → PHIPO:0000015` (reduced virulence). The value must be a term under
  `PHIPO:0001179` *infective ability phenotype* (the extension's range); confirmed against the
  PHI-Canto extension config — see the attested-relations list in `Ontology-Terms-Reference.md`.
- Choose the measured primary term to match the assay; keep the interpretive outcome in the
  extension.

## Expression levels

- **Never emit `Unknown` expression level** — it was retired. Real cases were almost always
  `not assayed` or `overexpression`; pick the one the paper supports. (`#70`, `#68`)

## WT controls and the "compared to control" model

- **No WT controls for single-species (pathogen) phenotypes.** The altered genotype is
  mentally compared to the reference/strain WT. (`#78`, `#115`)
- **WT controls ARE made for metagenotype annotations** — one control per phenotype — and
  linked from the mutant annotation via the `compared to control` annotation extension.
  (`#78`, `#79`)
- **The WT control metagenotype is created but not itself annotated** — it exists solely as
  the `compared to control` target, and gets no phenotype annotation of its own (in
  particular, not an "unaffected"/normal term). The 2020 PHI-Canto supplementary text's
  phrase "the control metagenotype, and its corresponding phenotype" predates the Sept 2020
  redesign and is superseded on this point. (Hsin-Yu Chang, `phi-weaver#9`, 2026-09-07)
- **Combined WT-pathogen / WT-host metagenotypes were tried and abandoned** (Sept 2020). Use a
  `specified-WT-gene` metagenotype instead (e.g. `GT2+(PH1) / WT-Ta(bobwhite)`). (`#78`)
- **`assayed_using` on protein-binding annotations is kept** even though it can duplicate the
  metagenotype's proteins — the assayed proteins are sometimes different from those in the
  metagenotype. (`#88`)

## Phenotype interpretation — effects that may be secondary to a growth / fitness defect

> **Provenance:** phiweaver **working convention**, adopted **2026-07-15** while curating
> PMID:42089373 (FpSdh subunits). **Not yet a PHI-base/curation team decision** — pending
> confirmation with biocurator Hsin-Yu Chang (discussion drafted). Treat as the current
> drafting rule; update the provenance to an issue number once the team settles it.

When a mutant shows a phenotype (e.g. reduced/abolished mycotoxin, altered pigment, lost
sporulation) **and** is also severely growth- or fitness-impaired, the phenotype may be a
downstream consequence of poor growth rather than a specific role of the gene. Rule:

- **Still annotate the observed phenotype.** Curation records what was observed; do not drop a
  real, figure-backed phenotype just because the mutant also grows poorly. Use the correct PHIPO
  term + evidence code.
- **Judge growth-independence from the experiment, and record it in the annotation comment.**
  Treat the phenotype as a **specific, growth-independent** effect (high confidence) when any of:
  the mutant grows **normally**; the readout is **normalised to biomass** (e.g. per mg dry
  weight); or **complementation restores** it.
- **When the phenotype co-occurs with a severe growth/fitness defect and is not separated** (no
  normal-growth comparison, not biomass-normalised, no rescue), annotate it **with an explicit
  comment that it may be pleiotropic / secondary to the growth defect**, and flag it for the
  curator. Do **not** present it as a direct/specific function.
- **Do not assert a specific molecular/biological function** (e.g. a GO annotation) on the basis
  of a growth-confounded phenotype alone.
- **Caveat on biomass normalisation:** normalising to dry weight strengthens confidence but does
  **not** fully exclude pleiotropy when the deleted gene is **core metabolism / respiration** — a
  cell that cannot respire may fail to make an energy-expensive secondary metabolite for reasons
  downstream of losing central metabolism, not a specific pathway role.

**Worked example (PMID:42089373, DON):** ∆FpSdhC2 loses DON with **normal growth**, a
biomass-normalised GC-MS readout, and complementation rescue → `PHIPO:0001445` (decreased level
of deoxynivalenol) annotated **with confidence**. ∆FpSdhA / ∆FpSdhB / ∆FpSdhD and the ∆FpSdhC1&2
double show **no detectable DON but are severely growth-impaired** (Sdh = core respiration) →
`PHIPO:0001445` annotated **with a "may be growth-secondary" comment**, flagged for the curator.

## Gene-for-gene and PHIPO_EXT

- **PHIPO_EXT terms are extension-only — NEVER a primary annotation term.** They belong in the
  `gene_for_gene_interaction` annotation extension; the primary term must be a PHIPO term.
  Using PHIPO_EXT as a primary term breaks the PHI-base 5 display and is flagged as a curation
  **error**. (`#249`)

## Disease name

- **Disease name is its own curation type**, attached to WT compatible/susceptible
  metagenotypes — **natural host + visible disease only**, all strain combinations, all WT
  genes, with tissue from BTO. (`#49`)
- **Do not apply a disease name** when no disease is observed, or on a non-natural host — e.g.
  don't use "rice blast" on a barley assay, or any disease name for effectors heterologously
  expressed in tobacco. (`#49`)

## Physical-interaction assays

- **BiFC → use interaction type `PCA`** (Protein-Fragment Complementation Assay) and note
  "BiFC" in the comment. PHI-Canto deliberately does not diverge from the BioGRID controlled
  vocabulary of interaction types, and BiFC is a PCA sub-type. (`#229`)

## Not needed / non-actions worth knowing

- **No special mechanism to "add an important background reference"** — PHI-base 5 already
  lists all papers for a gene together, by year, so the original and derived papers appear
  side by side. (`#215`)

---

## Open threads (were unresolved at collection date 2026-07-12)

- **Diploid mode:** enabled and used for a few *Candida albicans* chemistry sessions, but
  PHI-base 5 display support was unresolved; the interim workaround is to report diploid status
  in the background field. When/whether to use it beyond chemistry was still being written up.
  (`#169`, `#116`, `#127`)
- **Curating genotypes from genetic crosses:** raised, no decision reached. (`#134`)
- **`with_host_peptide` extension** is for a peptide's protein sequence (UniProt accession +
  residue range), not a generic "host peptide" — a possible rename to "with host peptide
  sequence" was discussed. Added ETI/PTI inducers go in **PHI-ECO**, not as bespoke extensions.
  (`#251`, `#230`)
