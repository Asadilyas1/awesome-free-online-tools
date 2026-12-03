# Contributing to Awesome Free Online Tools

Thanks for your interest in contributing! This list aims to be the definitive
directory of truly free, privacy-first online tools.

## Quality Criteria

Every tool submitted MUST meet ALL of these criteria:

### ✅ Required
1. **Completely free** - no credit card, no trial, no "pro tier for basic features"
2. **No signup for core features** - email walls disqualify
3. **No file uploads to third-party servers** (client-side processing preferred)
4. **No watermarks** on output
5. **Working in 2026** - no dead links or abandoned projects
6. **Clear privacy policy** accessible from the tool page
7. **No deceptive ads** or malware

### ❌ Automatic Rejection
- Tools requiring login
- Tools that upload user data to analyze
- "Free" tools with feature-blocking paywalls
- Tools with watermarked output on free tier
- Spam/affiliate farm sites
- SEO churn sites with no real tool

## Format Rules

### Entry Format
```markdown
- [Tool Name](https://example.com/tool) - Brief description one line under 80 chars.
```

### Rules
- **One line per tool** - no paragraphs
- **Description** in sentence case, ends with period
- **Alphabetical order** within each category (except featured items at top)
- **No emoji in descriptions** (except where functionally relevant)
- **No "the best" claims** - just describe what it does
- **Link text = tool name** - not "click here" or URL

### Good Example
```markdown
- [Squoosh](https://squoosh.app) - Browser-based image compressor with multiple format support.
```

### Bad Examples
```markdown
- 🔥 [THE BEST FREE TOOL EVER](https://example.com) - Click here for amazing features!!!
- [My Site](https://my-affiliate-url.com?ref=12345) - Just the best.
```

## Categories

Check if your tool fits an existing category. If not, open an issue to discuss
adding a new category BEFORE submitting a PR.

Current categories:
- All-in-One Tool Sites
- Calculators (General, Health, Finance)
- Developer Tools (Encoding, Data, Design)
- Unit Converters
- PDF Tools
- Image Tools
- Text Tools
- Generators
- Health & Fitness
- Finance Calculators
- Design Tools

## Submission Process

### Step 1: Fork
Click the "Fork" button at the top of the repo.

### Step 2: Branch
```bash
git checkout -b add-your-tool-name
```

### Step 3: Edit
Add your tool to the appropriate category in `README.md`. Follow:
- Format rules above
- Alphabetical order within category
- Verify the tool meets ALL criteria

### Step 4: Commit
```bash
git add README.md
git commit -m "Add Tool Name to Calculators"
```

### Step 5: Pull Request
- Title: `Add [Tool Name] to [Category]`
- Description: Explain why this tool deserves inclusion
- Include: direct link to the tool
- Confirm: the tool meets ALL criteria

### Step 6: Review
A maintainer will review within 7 days. Possible outcomes:
- ✅ Merged
- ⚠️ Changes requested (format, category, or description)
- ❌ Declined with reason (doesn't meet criteria)

## Removing a Tool

If a listed tool becomes paid, requires signup, or stops working:
1. Open an issue with the tool name and the problem
2. Optionally submit a PR removing it

## Code of Conduct

Be kind. Review suggestions with context. Reject with reasons, not dismissals.
This is a volunteer project; respect everyone's time.

## Questions?

Open an issue with the `question` label.

Thanks for making this list better! 🎉
