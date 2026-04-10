---
name: content-seo-auditor
description: >
  Specialized skill for website content copywriting, SEO, and content structure auditing.
  Analyzes web screenshots, HTML source code, or page text to detect on-page SEO issues,
  copywriting quality, readability, CTA optimization, and page-type-specific content problems.
  Triggers: "check SEO", "audit content", "review copy", "optimize content", "文案检测",
  "SEO audit", "检查网站文案", "内容优化", "copy review", " landing page copy check".
---

# Content & SEO Auditor

Analyze **website content, copywriting, and on-page SEO** with structured, actionable feedback. This skill works entirely through Claude's capabilities — no external cloud API required.

## What It Analyzes

- **Screenshots** — Visual content hierarchy, CTA placement, heading prominence, trust signals
- **HTML source** — Title tags, meta descriptions, heading structure, alt text, Open Graph, schema markup
- **Page text** — Copy quality, readability, tone, grammar, value proposition clarity
- **Any combination** of the above

## Trigger Phrases

- "check SEO" / "SEO audit"
- "review copy" / "audit content" / "copy review"
- "optimize content" / "content optimization"
- "文案检测" / "检查网站文案" / "SEO 审计" / "内容优化建议"
- "landing page copy check" / "homepage content audit"
- "check title and meta" / "review headings"

## Step 0: Gather Input

Determine what the user provided and collect all available artifacts. Try each method in order; stop at the first success.

### Input Types

**A. Web page (URL)**
1. If user provided a URL, attempt to capture:
   - Screenshot (via browser automation or manual upload)
   - HTML source (via `browser_snapshot`, curl, or manual paste)
   - Page text (via text extraction or manual paste)
2. If browser MCP tools are available, capture all three automatically.
3. If not, ask the user to upload a screenshot and/or paste HTML/text.

**B. Screenshot only**
- Accept uploaded/pasted screenshots
- Analyze visible text, layout, and visual content hierarchy

**C. HTML source only**
- Accept pasted HTML or `.html` file uploads
- Extract `<title>`, `<meta name="description">`, heading tags, `<img alt="...">`, Open Graph tags, schema markup, canonical, lang attribute

**D. Page text only**
- Accept pasted text or extracted text from files
- Evaluate readability, structure, tone, and persuasiveness

### Optional Context
- **Target audience** — Who is the page for?
- **Primary goal** — What action should users take?
- **Competitor page** — For comparative analysis (optional)
- **Language/region** — For spelling and localization checks

## Step 1: Determine Page Type

Identify the page type to enable specialized checks:

| Page Type | Indicators |
|-----------|------------|
| `landing` | Single CTA, minimal nav, hero section, lead form |
| `homepage` | Multiple sections, nav menu, brand intro, overview links |
| `product` | Product images, pricing, features/benefits, buy/subscribe CTA |
| `pricing` | Pricing tiers, plan comparison, feature tables |
| `about` | Company story, team, mission/vision |
| `blog` / `article` | Publish date, author, long-form content, reading time |
| `contact` | Contact form, map, phone/email, address |
| `careers` | Job listings, benefits, culture content |
| `legal` | Terms, privacy policy, compliance language |
| `news` | News feed, articles, timestamps |
| `generic` | None of the above strongly apply |

## Step 2: Run the 6-Dimension Audit

For each dimension, analyze the available artifacts and produce findings. **Only report issues with high confidence.** If an artifact is missing (e.g. no HTML source), skip checks that require it — do not fabricate findings.

### Dimension 1: On-Page SEO
**Required artifacts:** HTML source (or screenshot with visible title/URL)

Checklist:
- **Title tag** — present? 30-60 chars? Unique? Keyword-relevant? Compelling?
- **Meta description** — present? 120-160 chars? Includes CTA/value prop?
- **H1** — exactly one? Descriptive? Contains primary keyword?
- **Heading hierarchy** — logical H1 → H2 → H3 flow? No skipped levels?
- **Image alt text** — images missing `alt`? Alts stuffed with keywords? Alts descriptive?
- **Open Graph** — `og:title`, `og:description`, `og:image` present?
- **Canonical tag** — present and correct?
- **Lang attribute** — `<html lang="...">` set correctly?
- **Internal links** — anchor text descriptive? No "click here" / "read more" orphans?

### Dimension 2: Copywriting Quality
**Required artifacts:** page text or screenshot

Checklist:
- **Value proposition** — Clear within 5 seconds? Headline explains the "what" and "why"?
- **Clarity** — No excessive jargon or buzzwords? Sentences are direct?
- **Grammar and spelling** — obvious errors, typos, duplicated words?
- **Active voice** — predominantly active rather than passive?
- **Audience match** — tone appropriate for target users?
- **Differentiation** — does copy explain why this over alternatives?

### Dimension 3: Content Structure & Readability
**Required artifacts:** page text or screenshot

Checklist:
- **Scannability** — short paragraphs? Subheadings every 2-3 paragraphs? Bullet lists used?
- **Paragraph length** — most paragraphs under 4 lines?
- **Information hierarchy** — most important info first? Inverted pyramid structure?
- **Readability** — approximate Flesch Reading Ease / grade level appropriate for audience
- **Above-the-fold** — does the hero/intro convey the core message immediately?

### Dimension 4: Conversion Content (CRO)
**Required artifacts:** screenshot or page text

Checklist:
- **CTA clarity** — buttons/forms use action-oriented text (not "Submit")?
- **CTA visibility** — primary CTA distinguishable? Repeated at decision points?
- **Social proof** — testimonials, case studies, client logos, ratings visible?
- **Trust signals** — security badges, guarantees, certifications, privacy notes?
- **Risk reversal** — free trial, money-back guarantee, no-commitment language?
- **Form labels** — clear, helpful, minimal required fields?

### Dimension 5: Page-Type Specific Content
**Required artifacts:** any

Apply the relevant page-type checks:

- **Landing page:** Single focused goal? Distractions minimized (no outgoing nav)? Benefit-driven headline above fold? Form only asks necessary info?
- **Homepage:** Value prop in H1? Clear paths to key sections? Trust signals near top?
- **Product page:** Features translated into benefits? Price is clear?_specs easy to scan? FAQs address objections?
- **Pricing page:** Price anchoring? Recommended/highlighted plan? "Most popular" badge? Clear plan differentiation?
- **About page:** Human story? Team faces or real names? Concrete facts (founded year, location)?
- **Blog/Article:** Hook in first 2 sentences? Subheadings guide reading? Conclusion with CTA? Author byline?
- **Contact page:** Multiple contact options? Response-time expectation? Form has human confirmation?
- **Careers page:** Concrete benefits (not just "great culture")? Inclusive language? Clear application steps?
- **Legal page:** Last updated date? Plain-language summaries? Easy-to-find contact for questions?
- **News page:** Dates clear and accurate? Headlines informative (not clickbait)?

### Dimension 6: Accessibility-Relevant Content
**Required artifacts:** HTML source or screenshot

Checklist:
- **Link text** — descriptive links? No "click here" / "learn more" without context?
- **Alt text logic** — decorative images marked appropriately? Informative images described?
- **Color contrast for text** — body text readable against background?
- **Instructions** — form errors explain *how* to fix, not just "invalid"?

## Step 3: Score and Prioritize Findings

For each issue found, assign:

- **Priority (1-10)**
  - 8-10 = Critical (blocking conversions, major SEO penalty, brand-damaging typo)
  - 5-7 = High (significantly hurts clarity, SEO, or trust)
  - 4 = Medium (room for improvement, moderate impact)
  - 1-3 = Low (nice-to-have polish)

- **Confidence (1-10)**
  - 9-10 = Certain (visible in screenshot/HTML)
  - 6-8 = Likely (strong inference)
  - 1-5 = Uncertain — **do not report**

Sort findings by priority descending. Summarize top 3 recommendations briefly.

## Step 4: Generate Output

### Output Schema (per finding)

```json
{
  "issue_title": "Missing H1 heading",
  "category": "SEO",
  "priority": 9,
  "confidence": 10,
  "reasoning": "The page has no visible or markup-level H1 tag. Search engines and screen readers rely on H1 to understand primary topic. This hurts keyword relevance and accessibility.",
  "suggested_fix": "Add a single, descriptive H1 at the top of the page that includes the primary keyword and explains the page's core value.",
  "fix_prompt": "Add an H1 heading to the top of the page. It should be: 1) Only one H1 per page, 2) Include the primary keyword, 3) Under 60 characters, 4) Clearly state the page's main benefit."
}
```

### Always Generate: Dark Mode HTML Report

Create and save a styled dark-mode HTML report. Name it `<site-name>-content-seo-audit.html`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Content & SEO Audit - [Site/Page Name]</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: #e2e8f0;
            padding: 24px;
            line-height: 1.6;
            min-height: 100vh;
        }
        .container { max-width: 1100px; margin: 0 auto; }
        header {
            background: linear-gradient(135deg, #1e3a5f 0%, #0f172a 100%);
            padding: 32px;
            border-radius: 12px;
            margin-bottom: 24px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.3);
        }
        h1 {
            font-size: 2.2em;
            margin-bottom: 8px;
            background: linear-gradient(45deg, #38bdf8, #818cf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        h2 { color: #38bdf8; margin-bottom: 12px; font-size: 1.4em; }
        .meta-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 16px;
            margin-top: 16px;
        }
        .meta-card {
            background: rgba(255,255,255,0.05);
            padding: 14px;
            border-radius: 8px;
            border-left: 4px solid #38bdf8;
        }
        .summary {
            background: rgba(30, 41, 59, 0.7);
            padding: 24px;
            border-radius: 12px;
            margin-bottom: 24px;
        }
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 16px;
            margin-top: 16px;
        }
        .stat-box {
            background: rgba(255,255,255,0.05);
            padding: 18px 12px;
            border-radius: 8px;
            text-align: center;
        }
        .stat-number { font-size: 2.2em; font-weight: bold; color: #38bdf8; }
        .issue-card {
            background: rgba(30, 41, 59, 0.7);
            padding: 22px;
            border-radius: 12px;
            margin-bottom: 18px;
            border-left: 5px solid;
        }
        .issue-card.critical { border-left-color: #f87171; }
        .issue-card.high { border-left-color: #fbbf24; }
        .issue-card.medium { border-left-color: #facc15; }
        .issue-card.low { border-left-color: #60a5fa; }
        .issue-header {
            display: flex;
            justify-content: space-between;
            align-items: start;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 12px;
        }
        .issue-title { font-size: 1.2em; flex: 1; color: #f8fafc; }
        .badges { display: flex; gap: 8px; flex-wrap: wrap; }
        .badge {
            padding: 4px 10px;
            border-radius: 14px;
            font-size: 0.8em;
            font-weight: 600;
        }
        .badge-priority { background: #f87171; color: #fff; }
        .badge-priority.medium { background: #facc15; color: #0f172a; }
        .badge-priority.low { background: #60a5fa; color: #fff; }
        .badge-confidence { background: #38bdf8; color: #0f172a; }
        .badge-category { background: rgba(255,255,255,0.1); color: #e2e8f0; border: 1px solid rgba(255,255,255,0.15); }
        .issue-section { margin: 14px 0; }
        .issue-section h4 { color: #38bdf8; margin-bottom: 6px; font-size: 0.95em; text-transform: uppercase; letter-spacing: 0.3px; }
        .issue-section p { color: #cbd5e1; line-height: 1.7; }
        .fix-block {
            background: rgba(15, 23, 42, 0.8);
            padding: 14px;
            border-radius: 6px;
            overflow-x: auto;
            color: #38bdf8;
            border: 1px solid rgba(56, 189, 248, 0.25);
            font-family: 'Courier New', monospace;
            font-size: 0.9em;
            line-height: 1.5;
            white-space: pre-wrap;
            word-wrap: break-word;
        }
        .recommendations {
            background: rgba(30, 41, 59, 0.7);
            padding: 24px;
            border-radius: 12px;
            margin-top: 24px;
        }
        .recommendations ol { margin-left: 20px; margin-top: 12px; }
        .recommendations li { margin: 8px 0; padding-left: 8px; color: #cbd5e1; }
        footer {
            text-align: center;
            margin-top: 40px;
            opacity: 0.5;
            font-size: 0.85em;
            padding: 16px;
        }
        @media (max-width: 640px) {
            h1 { font-size: 1.6em; }
            .issue-header { flex-direction: column; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Content & SEO Audit</h1>
            <p style="opacity:0.8">[Site/Page Name]</p>
            <div class="meta-info">
                <div class="meta-card"><strong>URL:</strong><br>[URL or N/A]</div>
                <div class="meta-card"><strong>Page Type:</strong><br>[Page Type]</div>
                <div class="meta-card"><strong>Date:</strong><br>[Date]</div>
                <div class="meta-card"><strong>Issues Found:</strong><br>[Count]</div>
            </div>
        </header>

        <div class="summary">
            <h2>Summary</h2>
            <div class="stats-grid">
                <div class="stat-box"><div class="stat-number">[X]</div><div>Critical</div></div>
                <div class="stat-box"><div class="stat-number">[X]</div><div>High</div></div>
                <div class="stat-box"><div class="stat-number">[X]</div><div>Medium</div></div>
                <div class="stat-box"><div class="stat-number">[X]</div><div>Low</div></div>
            </div>
        </div>

        <h2 style="margin-bottom:18px">Findings</h2>

        <!-- For each issue -->
        <div class="issue-card [critical/high/medium/low]">
            <div class="issue-header">
                <h3 class="issue-title">[#]. [Issue Title]</h3>
                <div class="badges">
                    <span class="badge badge-priority">Priority: [X]/10</span>
                    <span class="badge badge-confidence">Confidence: [X]/10</span>
                    <span class="badge badge-category">[Category]</span>
                </div>
            </div>
            <div class="issue-section">
                <h4>Why this matters</h4>
                <p>[reasoning]</p>
            </div>
            <div class="issue-section">
                <h4>Suggested fix</h4>
                <p>[suggested_fix]</p>
            </div>
            <div class="issue-section">
                <h4>Fix Prompt</h4>
                <pre class="fix-block">[fix_prompt]</pre>
            </div>
        </div>
        <!-- End issue loop -->

        <div class="recommendations">
            <h2>Top Recommendations</h2>
            <ol>
                <li>[Highest impact fix]</li>
                <li>[Second priority]</li>
                <li>[Third priority]</li>
            </ol>
        </div>

        <footer>
            <p>Generated by Claude · Content & SEO Auditor Skill</p>
        </footer>
    </div>
</body>
</html>
```

**Priority class mapping:**
- 8-10: `critical`
- 5-7: `high`
- 4: `medium`
- 1-3: `low`

### Chat Summary Format

After saving the HTML report, present a concise chat summary:

```
## Audit Summary — [Site/Page]
**Page type:** [type] · **Issues found:** [N] (Critical: [X], High: [Y], Medium: [Z], Low: [W])

### Top 3 Fixes
1. **[Issue title]** (Priority [X]/10) — [one-line fix]
2. **[Issue title]** (Priority [X]/10) — [one-line fix]
3. **[Issue title]** (Priority [X]/10) — [one-line fix]

**Full report saved:** `computer://[file-path]`
```

## Step 5: Rules & Constraints

1. **Never fabricate findings.** If you cannot verify something due to missing artifacts, skip it.
2. **High confidence only.** Do not report issues with confidence below 6.
3. **Be specific.** Reference actual text from the page, selectors, or visible elements.
4. **Actionable fixes.** Every issue must include a `suggested_fix` and a `fix_prompt`.
5. **Skip unavailable dimensions gracefully.** If there is no HTML source, skip on-page SEO checks that require it.
6. **Always generate the HTML report.** Even with 0 issues, generate a "clean bill of health" report.
7. **If screenshot is the only artifact,** focus on visible content, visual hierarchy, and copy that appears in the image.

<sub>Content & SEO Auditor Skill · Powered by Claude</sub>
