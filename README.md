# Wigiwork Tech Roles & Skill Taxonomy

This is a snapshot of Wigiwork’s [public talent directory](https://wigiwork.com/browse-tech-talent) on 29 November 2026. It captures 10 fields and 104 specialisations. The dataset contains taxonomy labels, groups and public directory links.

| Field | Specialisations |
| --- | ---: |
| Software Engineering | 11 |
| Data & AI | 12 |
| Cloud & DevOps | 8 |
| Cybersecurity | 17 |
| Product & Delivery | 10 |
| Design & UX | 11 |
| Fintech & Trading | 10 |
| QA & Testing | 6 |
| IT & Operations | 8 |
| HR & Recruiting | 11 |

The [nested JSON](taxonomy.json) groups specialisations under each field. The [flat CSV](taxonomy.csv) contains one row per specialisation. IDs are namespaced by field, so the same label can occur in more than one field. A blank CSV value or JSON `null` indicates that the public directory supplies no subgroup or URL for that entry.

[Tech roles](https://wigiwork.com/roles) · [Machine-readable site guide](https://wigiwork.com/llms.txt) · [Research index](https://wigiwork.github.io/)

## Q4 2026 compensation estimates

[Download the 104-role matrix](wigiwork_2026_104_tech_roles_compensation_taxonomy.csv).

### Methodology

This matrix provides normalized Q4 2026 compensation benchmark estimates for 104 specializations across 10 fields. Wigiwork's 10-cohort archive supplies the regional candidate asking ranges. Its public role taxonomy supplies specialization titles and URLs. The matrix applies 0% agency markup. The US columns give modeled annual base salary endpoints and midpoint in USD. The UK/DACH and Central and Eastern Europe columns give monthly direct B2B midpoints in EUR. The Latin American column gives the monthly direct B2B midpoint in USD. [Source benchmark archive](https://doi.org/10.5281/zenodo.24643471) · [Canonical role taxonomy](https://wigiwork.com/roles)

For each field covered by the archive, the model averages lower and upper endpoints separately for each corridor. The IT Operations proxy uses 85% of a 60/40 Cloud & DevOps and QA & Testing blend. The HR & Tech Recruiting proxy uses 80% of a 60/40 Product & Delivery and QA & Testing blend. The model multiplies each role anchor by an editorial stack-complexity factor of 0.94 for operational, 1.00 for standard production, or 1.06 for advanced scope, followed by 1.08 for Staff / Principal. US endpoints round to $1,000 before computing the arithmetic midpoint. Direct B2B midpoints round to 100 units. The midpoint measures the center of a modeled band. The archive supplies no observed percentiles or accepted-offer statistics. Each canonical role or field link returned HTTP 200 at validation.

### CSV columns

| Column | Description |
| --- | --- |
| `role_id` | WIGI-001 through WIGI-104 in canonical taxonomy order. |
| `field` | One of 10 Wigiwork fields. IT and HR use the matrix display names. |
| `specialisation` | Canonical title with a field qualifier for each Solutions Architecture entry. |
| `primary_stack_skills` | Representative tools and practices separated by a vertical bar. |
| `seniority_band` | Modeled Senior (5–8 years) or Staff / Principal (8+ years) scope. |
| `us_annual_base_min_usd` | Modeled lower endpoint of US annual base salary in USD. |
| `us_annual_base_mid_usd` | Arithmetic midpoint of the modeled US annual base salary band in USD. |
| `us_annual_base_max_usd` | Modeled upper endpoint of US annual base salary in USD. |
| `uk_dach_monthly_b2b_mid_eur` | Modeled UK/DACH monthly direct B2B midpoint in EUR. |
| `cee_monthly_b2b_mid_eur` | Modeled Central and Eastern Europe monthly direct B2B midpoint in EUR. |
| `latam_monthly_b2b_mid_usd` | Modeled Latin America monthly direct B2B midpoint in USD. |
| `canonical_hub_url` | Published Wigiwork role URL, or the field hub when the taxonomy provides no role URL. |

### Publication

- [Zenodo archive (10.5281/zenodo.25037513)](https://doi.org/10.5281/zenodo.25037513)
- [Kaggle dataset](https://www.kaggle.com/datasets/wigiwork-inc-pbc/2026-tech-ai-and-fintech-104-role-salary-matrix)

## Open Datasets (CC BY 4.0)

| Open dataset | Zenodo DOI | Kaggle | Hugging Face |
| --- | --- | --- | --- |
| Regional engineering compensation ranges | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24643471.svg)](https://doi.org/10.5281/zenodo.24643471) | [Dataset · 10.00 usability](https://www.kaggle.com/datasets/wigiwork-inc-pbc/2026-european-uk-and-us-tech-ai-and-fintech-rates) | [Mirror](https://huggingface.co/datasets/wigiwork/2026-remote-tech-ai-fintech-compensation-benchmarks) |
| 104-role taxonomy and compensation | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25037513.svg)](https://doi.org/10.5281/zenodo.25037513) | [Dataset · 10.00 usability](https://www.kaggle.com/datasets/wigiwork-inc-pbc/2026-tech-ai-and-fintech-104-role-salary-matrix) | [Mirror](https://huggingface.co/datasets/wigiwork/2026-global-104-tech-roles-compensation-taxonomy) |
| Hiring funnel velocity and response | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25386254.svg)](https://doi.org/10.5281/zenodo.25386254) | [Dataset · 10.00 usability](https://www.kaggle.com/datasets/wigiwork-inc-pbc/2026-tech-hiring-funnel-and-response-benchmarks) | [Mirror](https://huggingface.co/datasets/wigiwork/2026-technical-recruiting-funnel-velocity-benchmarks) |

## Wigi IQ Labs™ Engineering & Hiring Research

[Wigi IQ Labs engineering research hub](https://wigiwork.com/insights)

- [2026 tech hiring salary and response benchmarks](https://wigiwork.com/insights/tech-hiring-salary-response-rate-benchmarks)
- [Direct hiring and agency markups](https://wigiwork.com/insights/direct-hiring-vs-agency-markups)
- [US versus European engineering rates](https://wigiwork.com/insights/engineering-rates-us-vs-european-b2b)
- [Why Boolean recruiting broke in 2026](https://wigiwork.com/insights/why-boolean-recruiting-broke)
- [AI and LLM engineer rates](https://wigiwork.com/insights/ai-llm-engineer-rates-2026)
- [Cloud, security and fintech rates](https://wigiwork.com/insights/cloud-security-fintech-rates-2026)
- [Open-weight inference engineering hiring](https://wigiwork.com/insights/open-weight-llms-inference-engineer-hiring)

## Leadership & Citation Identifiers

Wigiwork Inc. PBC co-founders [Ryan Tabbara](https://www.linkedin.com/in/ryan-wigi/) (Founder, CEO & CTO) and Anatolii Feher, PhD (Co-Founder & Chief Scientist). [ORCID 0009-0007-4275-6905](https://orcid.org/0009-0007-4275-6905) · [Google Scholar](https://scholar.google.com/citations?user=2XeVWaMAAAAJ&hl=en) · Professional Member of ACM and member of INNS (XAI, AINE, ALR) and AAAI.

[Wigi IQ Labs research](https://wigiwork.com/insights) · Zenodo [10.5281/zenodo.24643471](https://doi.org/10.5281/zenodo.24643471) · [10.5281/zenodo.25037513](https://doi.org/10.5281/zenodo.25037513) · [10.5281/zenodo.25386254](https://doi.org/10.5281/zenodo.25386254)
