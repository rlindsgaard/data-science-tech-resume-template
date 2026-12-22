# data-science-tech-resume-template
## OFFICIAL PUBLIC OVERLEAF TEMPLATE
https://www.overleaf.com/latex/templates/data-science-tech-resume-template/zcdmpfxrzjhv

Applicant tracking system (ATS), especially older ones, do not like PDFs that have links in them. If such an issue arises, simply take the output pdf and print to another pdf, which would be the quickest way to remove "active contents" in the file.

Resume template for data scientists, a complement to data-science-tech-cover-letter-template:
https://www.overleaf.com/latex/templates/data-science-tech-cover-letter-template/gbrcqktbsfxf

![cover](https://github.com/TimmyChan/data-science-tech-resume-template/blob/main/data_science_tech_resume_template1024_1.png?raw=true)

### Files:
- resume.tex: Main file
- platform_engineering_resume.tex: Platform engineering resume variant
- platform_sections/: Platform engineering-specific summary, skills, and experience
- devx_resume.tex: DevOps and developer productivity resume variant
- devx_sections/: DevOps and developer productivity-specific summary, skills, and experience
- _header.tex: header code
- TLCresume.sty: style file containing formatting details
- section/objective: https://www.indeed.com/career-advice/resumes-cover-letters/resume-objective-examples
- section/skills: table of skills
- section/experience: projects or roles
- section/education: schools and stuff
- section/activities: optional, could comment out in resume.tex.

### Downloading a PDF
Push a version tag starting with `v` (for example, `git tag v1.0.0 && git push origin v1.0.0`) to build `resume.pdf` and `platform_engineering_resume.pdf` and publish them as assets in a GitHub Release. Push, pull request, and manual workflow runs also provide those two PDFs in the `resume-pdf` Actions artifact. To build the DevOps and developer productivity variant locally, run `pdflatex devx_resume.tex` with TeX Live installed.


### Editor:
https://github.com/TimmyChan 
https://www.linkedin.com/in/timmy-l-chan/
#### Contributors: 
https://github.com/xiazeyu
https://github.com/iamgmujtaba
               
### Last Updated: April 11th, 2022
