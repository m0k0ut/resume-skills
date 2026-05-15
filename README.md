# resume-skills

A Claude Code plugin by **m0k0ut** — 20 skills covering the full job-search workflow: resume writing, ATS optimization, cover letters, LinkedIn, interview prep, salary negotiation, and offer comparison.

## Install

```sh
/plugin marketplace add m0k0ut/resume-skills
/plugin install resume-skills@resume-skills
```

After install, Claude will invoke the right skill automatically based on what you ask. You can also reference one explicitly, e.g. `use resume-tailor to ...`.

## Quick start

```
> Help me tailor my resume to this job posting: <paste JD>
> Rewrite these bullets to be more achievement-focused
> Generate a cover letter from my resume for this role
> Prep me for behavioral interviews using my resume
> Compare these two offers — base, equity, benefits
```

## Skills

| Skill | Purpose |
|---|---|
| `resume-tailor` | Customize resume for a specific job posting |
| `resume-ats-optimizer` | Pass Applicant Tracking Systems |
| `resume-bullet-writer` | Turn weak bullets into achievement statements |
| `resume-quantifier` | Add metrics and estimate impact numbers |
| `resume-formatter` | Clean, ATS-friendly layout |
| `resume-section-builder` | Build / rewrite individual sections |
| `resume-version-manager` | Track master + tailored versions |
| `tech-resume-optimizer` | SWE / PM / technical roles |
| `executive-resume-writer` | C-suite, VP, director resumes |
| `creative-portfolio-resume` | Visual resumes for creative roles |
| `academic-cv-builder` | Faculty / research CVs with publications |
| `portfolio-case-study-writer` | Expand bullets into case studies |
| `cover-letter-generator` | Personalized cover letters |
| `linkedin-profile-optimizer` | LinkedIn for recruiter visibility |
| `reference-list-builder` | Format professional references |
| `job-description-analyzer` | Match score + gap analysis |
| `interview-prep-generator` | STAR stories and practice questions |
| `salary-negotiation-prep` | Market rates and counter-offer scripts |
| `offer-comparison-analyzer` | Side-by-side offer comparison |
| `career-changer-translator` | Translate skills across industries |

## Recommended workflow

1. `job-description-analyzer` — score the posting against your background
2. `resume-tailor` — customize the resume to emphasize the right experience
3. `resume-ats-optimizer` — verify keyword coverage and parsing
4. `cover-letter-generator` — produce a matching cover letter
5. `interview-prep-generator` — prep STAR stories once you land the interview
6. `salary-negotiation-prep` / `offer-comparison-analyzer` — close the deal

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

## Contributing

Issues and PRs welcome at <https://github.com/m0k0ut/resume-skills>.

## Author

**m0k0ut** — <https://github.com/m0k0ut>

## License

MIT — see [LICENSE](LICENSE).
