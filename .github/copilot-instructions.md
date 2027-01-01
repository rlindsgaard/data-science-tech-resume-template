# Copilot instructions

## Project map

This repository contains three LaTeX resumes with a shared header and style. `resume.tex` is the data science/technology resume root document, `platform_engineering_resume.tex` is the platform engineering variant, and `devx_resume.tex` is the DevOps and developer productivity variant. Each root defines contact details and controls section order; all load `_header.tex` and `TLCresume.sty`. Content is split into:

- `sections/objective.tex` — opening professional summary, included before Skills.
- `sections/skills.tex` — skills grouped into Programming and Tools, DevOps, Productivity, and Communication.
- `sections/experience.tex` — technical roles and accomplishments.
- `sections/education.tex` — degrees and graduation years.
- `sections/activities.tex` — volunteer, community, and other activities.
- `platform_sections/objective.tex`, `skills.tex`, `experience.tex`, `education.tex`, and `activities.tex` — corresponding platform-engineering-specific content.
- `devx_sections/objective.tex`, `skills.tex`, `experience.tex`, `education.tex`, and `activities.tex` — corresponding DevOps and developer productivity content.

## Where to make common changes

- **Add or update work experience:** update the relevant experience file in each resume variant (`sections/experience.tex`, `platform_sections/experience.tex`, and/or `devx_sections/experience.tex`) so shared factual history stays consistent while accomplishments are emphasized for the target role. Keep roles in reverse chronological order. A role heading uses `\subsection{{Role \hfill Start --- End}}`; follow it with organization, URL, and location in `\subtext{...}` and accomplishments in a `zitemize` list. When several roles belong to one organization, group the role headings first, then use one organization line and shared accomplishment list, matching the existing CSIS example. Do not invent dates, employers, locations, URLs, or accomplishments.
- **Change a skill:** edit the relevant row in the applicable skills file (`sections/skills.tex`, `platform_sections/skills.tex`, and/or `devx_sections/skills.tex`); keep the lists targeted to each role and qualifications factually consistent. Do not change the style file for content edits. Each category is a `\subsection` followed by a three-column `tabular`. Rows use `\skills{Category}` in the first column and the comma-separated skills in the third, ending with `\\`.
- **Update a professional summary:** edit the relevant variant's `objective.tex` and keep its positioning specific to that resume.
- **Update education or activities:** edit the applicable variant's `education.tex` or `activities.tex`; keep shared biographical details consistent across variants. Education entries use `\skills{Degree}`, italicized institution, and a right-aligned year.
- **Tailor a resume variant to a role:** before editing, check the repository root for `agent-evaluation.<variant>.md` (for example, `agent-evaluation.platform.md`). If it exists, use its accumulated similarities, role-specific variations, and evidence-backed phrasing to guide skill and experience selection. Update that log with reusable insights from each new posting, distinguishing verified resume evidence from requirements that are not supported; never turn a job requirement into a resume claim without factual source material. Evaluation logs must contain cleansed, anonymized information only: use generic role labels, omit employer/team/candidate/customer names and contact details, remove exact dates, metrics, and unique identifiers, and summarize rather than quote source material. Retain only non-identifying, reusable role patterns, technology themes, and generalized evidence categories.
- **Change name, contact details, or profile links:** update the definitions in `resume.tex`, `platform_engineering_resume.tex`, and `devx_resume.tex` (`\name`, `\phone`, `\city`, `\email`, `\LinkedIn`, `\github`, and `\role`). Their presentation and link destinations are in `_header.tex`.
- **Change section order or include/exclude a section:** edit the corresponding `\section` and `\input` lines in the relevant resume root. Activities are currently included after a page break in both resumes.
- **Change visual styling or layout:** edit `TLCresume.sty` for shared typography, margins, colors, section formatting, links, and list spacing; edit `_header.tex` for header layout. Avoid styling changes when the request is only to change resume content.
- **Add or maintain a resume variant:** give it its own root `.tex` file and section directory, reuse the shared header and style, and keep its content aligned with the supplied facts. Treat pipeline support as required, not optional: update `README.md`, this file, and `.github/workflows/build-pdf.yml` in the same change. The workflow must compile every resume root, upload every generated PDF as an Actions artifact, and attach every PDF to the tagged GitHub Release. Before considering a variant complete, verify that its root filename appears in a compile step and its matching `.pdf` appears in both the artifact paths and release command. When adding, renaming, or removing a resume or section, update all affected root inputs, documentation, and build/release paths in the same change.

## Editing conventions

- Keep content in its existing section file; do not move resume text into `resume.tex` or the style file.
- Preserve the existing LaTeX structure and macros: `\section`, `\subsection`, `\subtext`, `\skills`, and `zitemize`. Use `---` for date ranges where the surrounding entries do.
- Keep accomplishment lists concise and factual, preserving the existing tone and tense unless asked to revise them.
- Escape LaTeX special characters in plain text where needed (for example `&` as `\&` and `%` as `\%`). Keep braces balanced and table row endings intact.
- Do not alter personal details or existing resume claims unless requested. For new biographical details, use only information supplied by the user.
- Avoid unrelated cleanup or formatting changes in the template and existing resume content.

## Build and verification

The GitHub Actions workflow compiles `resume.tex`, `platform_engineering_resume.tex`, and `devx_resume.tex` with `pdflatex`, uploads all three PDFs as one Actions artifact, and publishes all three PDFs to tagged GitHub Releases. For local builds, run `pdflatex resume.tex`, `pdflatex platform_engineering_resume.tex`, and `pdflatex devx_resume.tex` when TeX Live is installed. `build-document.sh` runs only the primary resume build inside the `data-science-tech-resume-template` Docker image, which must already exist locally; this repository does not include a Dockerfile for building that image. For content-only changes, compile the relevant resume root and confirm the edited section is included by it.
