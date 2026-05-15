# resume-skills

A Claude Code plugin by **mokout** — 20 skills covering the full job-search workflow: resume writing, ATS optimization, cover letters, LinkedIn, interview prep, salary negotiation, and offer comparison.

## Install

```sh
/plugin marketplace add mokout/resume-skills
/plugin install resume-skills@resume-skills
```

(Replace `mokout/resume-skills` with the GitHub `owner/repo` once published, or use a local path for testing.)

## Skills

| Skill | Purpose |
|---|---|
| `resume-skills:resume-tailor` | Customize resume for a specific job posting |
| `resume-skills:resume-ats-optimizer` | Pass Applicant Tracking Systems |
| `resume-skills:resume-bullet-writer` | Turn weak bullets into achievement statements |
| `resume-skills:resume-quantifier` | Add metrics and estimate impact numbers |
| `resume-skills:resume-formatter` | Clean, ATS-friendly layout |
| `resume-skills:resume-section-builder` | Build/rewrite individual sections |
| `resume-skills:resume-version-manager` | Track master + tailored versions |
| `resume-skills:tech-resume-optimizer` | SWE / PM / technical roles |
| `resume-skills:executive-resume-writer` | C-suite, VP, director resumes |
| `resume-skills:creative-portfolio-resume` | Visual resumes for creative roles |
| `resume-skills:academic-cv-builder` | Faculty/research CVs with publications |
| `resume-skills:portfolio-case-study-writer` | Expand bullets into case studies |
| `resume-skills:cover-letter-generator` | Personalized cover letters |
| `resume-skills:linkedin-profile-optimizer` | LinkedIn for recruiter visibility |
| `resume-skills:reference-list-builder` | Format professional references |
| `resume-skills:job-description-analyzer` | Match score + gap analysis |
| `resume-skills:interview-prep-generator` | STAR stories and practice questions |
| `resume-skills:salary-negotiation-prep` | Market rates and counter-offer scripts |
| `resume-skills:offer-comparison-analyzer` | Side-by-side offer comparison |
| `resume-skills:career-changer-translator` | Translate skills across industries |

## Structure

```
resume-skills/
├── .claude-plugin/
│   ├── plugin.json       # plugin manifest
│   └── marketplace.json  # marketplace manifest (this repo is its own marketplace)
├── skills/               # 20 SKILL.md directories
├── LICENSE               # MIT
└── README.md
```

## Author

**mokout**

## License

MIT — see [LICENSE](LICENSE).
