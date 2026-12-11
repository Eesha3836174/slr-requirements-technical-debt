# Review protocol (summary)

Compiled on 11 December 2026 from the method section of the manuscript. It is not the original dated protocol.

**Review:** Downstream cost, rework and quality consequences of requirements technical debt.
**Author:** Eesha Naveed. **Supervisor:** Dr. Tauqeer Ul Amin.
**Guidelines:** Kitchenham and Charters (2007); PRISMA 2020.

## Research questions
| ID | Research question |
|---|---|
| RQ1 | How is requirements technical debt defined and identified in empirical studies? |
| RQ2 | What later cost, rework or quality consequences are measured, and which requirements-debt conditions are linked to them? |
| RQ3 | What longitudinal evidence exists, and which confounding factors (for example project complexity) support or limit causal claims about those consequences? |

## Sources and period
IEEE Xplore, ACM Digital Library, ScienceDirect, Scopus and Google Scholar (supplementary), 2015 to 2026. Peer-reviewed journal articles and full conference papers in English. Search strings are in `02_search/`.

## Eligibility criteria
| ID | Inclusion criterion | ID | Exclusion criterion |
|---|---|---|---|
| I1 | Focuses on RTD, requirement SATD, requirements documentation debt, or requirements engineering quality deficits (smells, ambiguity, volatility, specification defects, process debt) | E1 | Not in English, or full text cannot be retrieved |
| I2 | Published between 2015 and 2026 (including Early Access articles) | E2 | Short papers (under 4 pages), posters, editorials or extended abstracts |
| I3 | Empirical studies (case studies, surveys, interviews, repository mining, controlled experiments, industrial project data); systematic secondary studies (SLRs, mapping studies, multivocal reviews) on RTD or RE quality; and validated conceptual or tool frameworks (e.g., ontologies, NLP detection tools) that target requirements debt or requirements smells | E3 | Duplicate or earlier conference version of an included journal extension (the most complete version is kept) |
| I4 | Addresses definition or detection (RQ1), impact, cost or rework measurement (RQ2), longitudinal or causal factors (RQ3), or general literature synthesis | E4 | Non-software-engineering or non-requirements domains (e.g., civil construction, metal 3D printing, nuclear standards); conceptual frameworks, ontologies or tool proposals without empirical evaluation |

## Selection
Two reviewers screen records independently. Disagreements are resolved by consensus on the full text.

## Quality assessment
Yes = 1, Partly = 0.5, No = 0. Inclusion cut-off: 2.0 of 4.0.

| ID | Quality criterion | Scoring |
|---|---|---|
| Q1 | Empirical method clarity: Is the research design (case study, survey, repository mining, experiment) clearly stated and appropriate for studying RTD? | Yes (1.0): design and execution fully detailed. Partly (0.5): method mentioned but execution details missing. No (0): vague, missing or anecdotal. |
| Q2 | Data and metrics: Does the study present concrete quantitative data or verified qualitative evidence on requirements debt, rework hours, maintenance overhead or quality decay? | Yes (1.0): explicit empirical metrics. Partly (0.5): high-level or partial metrics. No (0): none reported. |
| Q3 | Context and validity: Does the paper describe its project context (team size, domain, agile framework) and address internal, external or construct validity threats? | Yes (1.0): context clear and threats analysed. Partly (0.5): basic context without validity analysis. No (0): context omitted. |
| Q4 | Traceability and transparency: Are data collection and analysis steps reported so that findings can be independently verified? | Yes (1.0): fully transparent and reproducible. Partly (0.5): key analysis steps missing. No (0): opaque. |

## Data extraction and synthesis
Fields are listed in `07_data_extraction/`. Synthesis is thematic and narrative, with frequency counts. No meta-analysis.

## Deviation
Backward and forward snowballing was added after database screening.
