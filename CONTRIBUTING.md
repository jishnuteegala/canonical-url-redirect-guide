# Contributing to the Canonical URL Redirect Guide

First off, thank you for considering contributing to this guide! It's people like you who help make custom domain setup less confusing for everyone.

## How Can I Contribute?

### 🐛 Reporting Issues

Found something wrong, unclear, or out of date? Please [open an issue](https://github.com/jishnuteegala/canonical-url-redirect-guide/issues) and include:

- Your **DNS provider** (Cloudflare, Namecheap, Route 53, etc.)
- Your **host** (Vercel, Netlify, GitHub Pages, etc.)
- Which section of the guide you were following
- What you expected to happen vs. what actually happened
- **Redacted screenshots** if helpful (blur or crop out your real domain, account details, and any tokens)

### 💡 Suggesting Enhancements

Have an idea to improve the guide? Open an issue describing:

- What section could be improved (or what new section is missing)
- Why the change would help beginners
- Any references or documentation that support the suggestion

### 📝 Pull Requests

1. Fork the repository
2. Create a branch from `main` (e.g. `feature/add-route53-instructions`)
3. Make your changes, following the style guidelines below
4. Test any commands you add or change
5. Commit using the commit message guidelines below
6. Open a pull request describing what you changed and why

### 📋 Style Guidelines

- Present exact field values in **tables**, matching the style of the existing steps
- Test every command before adding it to the guide
- Use `yourdomain.com` as the placeholder domain throughout
- **Never include real domains or IPs** beyond documented provider values (e.g. `76.76.21.21` for Vercel, `75.2.60.5` for Netlify)
- Keep the tone friendly, precise, and beginner-first
- Use plain English; avoid unexplained jargon
- Add troubleshooting entries as `###` subsections under the Troubleshooting heading

### 📝 Commit Message Guidelines

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

- `docs:` — documentation content changes
- `fix:` — corrections to wrong values or broken commands
- `style:` — formatting, typos, whitespace
- `refactor:` — restructuring sections without changing meaning
- `chore:` — maintenance tasks (badges, links, metadata)
- `release:` — version bumps and changelog updates

Use scopes where useful, such as `dns`, `vercel`, `troubleshooting`, `faq`.

If a change renames a section heading (and therefore breaks anchor links), note it with a `BREAKING CHANGE:` footer so links can be updated.

Examples:

```
docs(dns): add Route 53 instructions for the apex record
fix(vercel): correct the newer project-specific A record IP
docs(troubleshooting): add entry for AAAA record conflicts
style(faq): fix typo in trailing slash answer
refactor: split Step 6 into redirect matrix and chain check
release: v1.1
```

### 🌍 Translations

Translations are very welcome! Add a translated README as `README.[lang].md` (e.g. `README.es.md`, `README.hi.md`) and link it from the top of the main README in your pull request.

### ✅ Good First Contributions

- Fix typos or broken links
- Add instructions for another DNS provider (Namecheap, Route 53, Porkbun)
- Add instructions for another host (Netlify, Fly.io, Render)
- Add redacted screenshots of the dashboard steps
- Improve a troubleshooting entry with a clearer fix
- Translate the guide into another language

## Code of Conduct

### Our Pledge

We pledge to make participation in this project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Expected Behaviour

- Using welcoming and inclusive language
- Being respectful of differing viewpoints and experiences
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

### Unacceptable Behaviour

- The use of sexualised language or imagery
- Trolling, insulting or derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without explicit permission
- Other conduct which could reasonably be considered inappropriate in a professional setting

## Questions?

If you have questions about contributing, feel free to [open a discussion](https://github.com/jishnuteegala/canonical-url-redirect-guide/discussions) or reach out via an issue.

## Recognition

All contributors will be recognised in a CONTRIBUTORS.md file. Every contribution, no matter how small, is appreciated!

---

Thank you for helping make custom domain setup accessible to everyone! 🙏
