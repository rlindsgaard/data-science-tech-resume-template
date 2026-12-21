# Copilot instructions

## Project map

This repository builds one LaTeX resume. `resume.tex` is the root document: it defines the contact details and controls section order. It loads `_header.tex` for the contact header and `TLCresume.sty` for document styling and shared commands. Resume content is split into:

- `sections/objective.tex` — opening professional summary, included before Skills.
- `sections/skills.tex` — skills grouped into Programming and Tools, DevOps, Productivity, and Communication.
- `sections/experience.tex` — technical roles and accomplishments.
- `sections/education.tex` — degrees and graduation years.
- `sections/activities.tex` — volunteer, community, and other activities.

## Where to make common changes

- **Add or update work experience:** edit `sections/experience.tex`. Keep roles in reverse chronological order. A role heading uses `\subsection{{Role \hfill Start --- End}}`; follow it with organization, URL, and location in `\subtext{...}` and accomplishments in a `zitemize` list. When several roles belong to one organization, group the role headings first, then use one organization line and shared accomplishment list, matching the existing CSIS example. Do not invent dates, employers, locations, URLs, or accomplishments.
- **Change a skill:** edit the relevant row in `sections/skills.tex`; do not change the style file for content edits. Each category is a `\subsection` followed by a three-column `tabular`. Rows use `\skills{Category}` in the first column and the comma-separated skills in the third, ending with `\\`. Add a row within the relevant table or add a new category using the same structure.
- **Update the professional summary:** edit `sections/objective.tex`.
- **Update education:** edit `sections/education.tex`; entries use `\skills{Degree}`, italicized institution, and a right-aligned year.
- **Update activities:** edit `sections/activities.tex`, following its heading, organization/location subtext, and description pattern.
- **Change name, contact details, or profile links:** edit the definitions in `resume.tex` (`\name`, `\phone`, `\city`, `\email`, `\LinkedIn`, `\github`, and `\role`). Their presentation and link destinations are in `_header.tex`.
- **Change section order or include/exclude a section:** edit the corresponding `\section` and `\input` lines in `resume.tex`. Activities are currently included after a page break.
- **Change visual styling or layout:** edit `TLCresume.sty` for shared typography, margins, colors, section formatting, links, and list spacing; edit `_header.tex` for header layout. Avoid styling changes when the request is only to change resume content.

## Editing conventions

- Keep content in its existing section file; do not move resume text into `resume.tex` or the style file.
- Preserve the existing LaTeX structure and macros: `\section`, `\subsection`, `\subtext`, `\skills`, and `zitemize`. Use `---` for date ranges where the surrounding entries do.
- Keep accomplishment lists concise and factual, preserving the existing tone and tense unless asked to revise them.
- Escape LaTeX special characters in plain text where needed (for example `&` as `\&` and `%` as `\%`). Keep braces balanced and table row endings intact.
- Do not alter personal details or existing resume claims unless requested. For new biographical details, use only information supplied by the user.
- Avoid unrelated cleanup or formatting changes in the template and existing resume content.

## Build and verification

The GitHub Actions workflow compiles `resume.tex` with `pdflatex`. For a local build, run `pdflatex resume.tex` when TeX Live is installed. `build-document.sh` runs that command inside the `data-science-tech-resume-template` Docker image, which must already exist locally; this repository does not include a Dockerfile for building that image. For content-only changes, the relevant check is a successful LaTeX compilation; make sure the edited section is included by `resume.tex`.
