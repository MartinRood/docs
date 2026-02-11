# Mintlify Documentation Project

## Project overview

This is a documentation site built with [Mintlify](https://mintlify.com), a documentation-as-code platform powered by Next.js. Content is authored in MDX (Markdown + JSX) with YAML frontmatter, and the site is configured through a central `docs.json` file.

## Repository structure

```
docs/
├── docs.json                  # Primary config: navigation, theme, colors, metadata
├── .mintignore                # Files/dirs excluded from Mintlify builds
├── index.mdx                  # Homepage
├── quickstart.mdx             # Quickstart guide
├── development.mdx            # Local development guide
├── essentials/                # Writing and customization guides
│   ├── markdown.mdx
│   ├── code.mdx
│   ├── images.mdx
│   ├── navigation.mdx
│   ├── reusable-snippets.mdx
│   └── settings.mdx
├── ai-tools/                  # AI tool integration guides
│   ├── claude-code.mdx
│   ├── cursor.mdx
│   └── windsurf.mdx
├── api-reference/             # API documentation
│   ├── introduction.mdx
│   ├── openapi.json           # OpenAPI 3.1.0 spec (Plant Store example)
│   └── endpoint/              # Endpoint documentation pages
│       ├── get.mdx
│       ├── create.mdx
│       ├── delete.mdx
│       └── webhook.mdx
├── snippets/                  # Reusable MDX snippets
│   └── snippet-intro.mdx
├── images/                    # Static image assets
├── logo/                      # Brand logos (light.svg, dark.svg)
└── favicon.svg
```

## Tech stack

- **Mintlify** - Documentation platform (Next.js-based)
- **MDX** - Content format (Markdown + React components)
- **Mintlify CLI** (`mint`) - Local development and validation
- **Node.js** v19+ required
- **OpenAPI 3.1.0** - API specification format

## Development commands

```bash
npm i -g mint          # Install Mintlify CLI
mint dev               # Start local preview at http://localhost:3000
mint dev --port 3333   # Run on custom port
mint broken-links      # Validate all links
npm mint update        # Update CLI to latest version
```

## Configuration

`docs.json` is the central configuration file controlling:
- Navigation structure (tabs, groups, page ordering)
- Theme and colors (`"theme": "mint"`, primary `#16A34A`)
- Logo paths, favicon, navbar links
- Footer and social links
- Contextual AI tool integrations

All pages must be explicitly listed in `docs.json` navigation to appear in the sidebar. Pages not listed are still accessible via search and direct URL.

## Content conventions

### File format

- All content pages use `.mdx` extension
- Files and folders use **kebab-case** (`claude-code.mdx`, `api-reference/`)
- Draft content uses `*.draft.mdx` extension or goes in `drafts/` directory
- Do not create a top-level `api/` folder (reserved by Next.js); use `api-reference/` instead

### Frontmatter

Every MDX page requires YAML frontmatter:

```yaml
---
title: "Clear, descriptive page title"
description: "Concise summary for SEO and navigation"
icon: "optional-icon-name"      # Optional: Font Awesome icon
sidebarTitle: "Short nav title" # Optional: if sidebar title should differ
---
```

### Writing standards

- Use active voice and second person ("you")
- Keep sentences concise: one idea per sentence
- Use sentence case for headings
- Bold UI elements: Click **Settings**
- Use `code formatting` for filenames, commands, paths, and code references
- Include prerequisites at the start of procedural content
- Lead with the goal, then explain the steps

### Internal links

- Use root-relative paths: `[link text](/folder/page)`
- Do not include `.mdx` extension in links
- Avoid relative paths (`../page`) when possible

### Code blocks

- Always include a language identifier: ` ```javascript `
- Add filenames when relevant: ` ```javascript filename.js `
- Use realistic parameter values, not `foo` or `bar`
- Include error handling in API examples
- Test all code examples before publishing

### Images

- Max file size: 5MB
- Always include alt text: `![description](/images/file.png)`
- Supported formats: PNG, JPG, SVG, embedded media

### Mintlify components

Use built-in Mintlify components instead of raw HTML:
- `<Card>`, `<Columns>` - Layout and navigation cards
- `<Tip>`, `<Note>`, `<Warning>`, `<Info>` - Callouts
- `<Steps>`, `<Step>` - Procedural instructions
- `<Accordion>`, `<AccordionGroup>` - Collapsible content
- `<Frame>` - Image framing
- `<Tabs>`, `<Tab>` - Tabbed content

Full component reference: https://www.mintlify.com/docs/components

## Deployment

- **Automatic**: Mintlify GitHub App deploys on push to default branch
- **Manual**: Via the Mintlify Dashboard at https://dashboard.mintlify.com
- No traditional CI/CD pipeline; Mintlify handles builds and deployment internally

## Git workflow

- NEVER use `--no-verify` when committing
- NEVER skip or disable pre-commit hooks
- Ask how to handle uncommitted changes before starting work
- Create a new branch when no clear branch exists for changes
- Commit frequently throughout development
- Run `mint broken-links` before pushing to catch broken links

## Do not

- Edit `docs.json` without understanding the full navigation structure
- Remove existing pages without checking for inbound links
- Use HTML when an MDX component exists for the same purpose
- Add pages to navigation that don't exist yet
- Skip frontmatter on any MDX file
- Use absolute URLs for internal links
- Include untested code examples
- Make assumptions about content or structure; ask for clarification instead
