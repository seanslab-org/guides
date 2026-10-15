# ASD-STE100 response rule

- [x] Add the same standing response rule to AGENTS.md, CLAUDE.md, and Engineering Guide.md. Check matching text and preserve existing rules.
- [x] Verify the diff and obtain independent review before pushing to GitHub.

## Review

- PASS: identical rule in all three target files; AGENTS.md and CLAUDE.md are byte-for-byte identical.
- PASS: git diff --check. Documentation-only change; no runtime tests required.
- Independent reviewer /root/review approved with no blocking findings.
- Limitation: these files provide persistent project instructions and reusable prompt text; they do not change the platform system prompt.
