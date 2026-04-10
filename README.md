# Content & SEO Auditor Skill for Claude

A specialized Claude Skill for analyzing website content, copywriting, and on-page SEO.

## What is this?

This is a `SKILL.md` file that extends Claude's capabilities with structured content auditing. Upload or reference it in Claude Chat, Claude Code, or Claude CoWork to instantly get expert-level feedback on your website's copy, SEO setup, and content structure.

## Features

- **On-Page SEO Audit** — Title, meta description, H1, heading hierarchy, alt text, Open Graph, canonical, lang attributes
- **Copywriting Quality** — Value proposition clarity, grammar, tone, audience match, differentiation
- **Readability & Structure** — Scannability, paragraph length, information hierarchy, above-the-fold messaging
- **Conversion Content (CRO)** — CTA clarity, social proof, trust signals, risk reversal
- **Page-Type Specific Checks** — Tailored rules for landing pages, homepages, product/pricing pages, blogs, about/contact/careers/legal/news pages
- **Accessibility-Relevant Content** — Link text quality, alt text logic, color contrast for text, form instructions

## Installation

### Claude Chat
1. Upload `content-seo-auditor-skill.md` directly into the chat
2. Ask: `audit the SEO for https://example.com`

### Claude Code
```bash
claude --skill-file /path/to/content-seo-auditor-skill.md "audit content for https://example.com"
```
Or add the skill file via Settings → Capabilities → Add skill file.

### Claude CoWork
Place `content-seo-auditor-skill.md` in the root of your project repository.

## Usage Examples

- "SEO audit for https://example.com"
- "review the copy on this landing page"
- "check content structure of my homepage"
- "optimize website content"
- "文案检测"
- "检查网站文案和SEO"
- "landing page copy check"

## Output

Every audit generates:
- A **dark mode HTML report** saved to your workspace
- A **chat summary** with top-priority fixes
- **Actionable recommendations** with ready-to-use `fix_prompt` snippets

## Repository Contents

| File | Description |
|------|-------------|
| `content-seo-auditor-skill.md` | The Claude Skill file — upload this to Claude |
| `README.md` | This file |

## License

MIT License — feel free to use, modify, and share.
