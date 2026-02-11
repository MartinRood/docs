# Mintlify Documentation Starter Kit

## Project overview

This is a Mintlify-powered documentation site (the "Mint Starter Kit"). It uses MDX files with YAML frontmatter to generate a static documentation site. There is no application code, test suite, or build pipeline beyond the Mintlify CLI — all content is MDX pages rendered by the Mintlify platform.

## Repository structure

```
docs/
├── docs.json                  # Central config: theme, navigation, navbar, footer
├── index.mdx                  # Landing page
├── quickstart.mdx             # Three-step getting started guide
├── development.mdx            # Local development setup instructions
├── ai-tools/                  # Guides for AI editor integrations
│   ├── claude-code.mdx
│   ├── cursor.mdx
│   └── windsurf.mdx
├── api-reference/             # API documentation section
│   ├── introduction.mdx
│   ├── openapi.json           # OpenAPI 3.1.0 spec (Plant Store example)
│   └── endpoint/              # Individual endpoint pages
│       ├── get.mdx
│       ├── create.mdx
│       ├── delete.mdx
│       └── webhook.mdx
├── essentials/                # Core documentation guides
│   ├── settings.mdx
│   ├── navigation.mdx
│   ├── markdown.mdx
│   ├── code.mdx
│   ├── images.mdx
│   └── reusable-snippets.mdx
├── snippets/                  # Reusable MDX fragments (not standalone pages)
│   └── snippet-intro.mdx
├── images/                    # Static image assets (PNG)
├── logo/                      # Light and dark SVG logos
├── AGENTS.md                  # AI agent instructions (default template)
├── CONTRIBUTING.md            # Contribution guidelines
└── .mintignore                # Files excluded from Mintlify builds
```

## Key configuration

### `docs.json`

This is the single source of truth for site configuration. It controls:

- **Theme**: `mint`
- **Site name**: `Mint Starter Kit`
- **Colors**: primary `#16A34A`, light `#07C983`, dark `#15803D`
- **Navigation**: two tabs — "Guides" (4 groups) and "API reference" (2 groups)
- **Logo**: `/logo/light.svg` and `/logo/dark.svg`
- **Navbar**: support email link + dashboard button
- **Footer**: social links (X, GitHub, LinkedIn)
- **Contextual options**: copy, view, ChatGPT, Claude, Perplexity, MCP, Cursor, VSCode

Always read `docs.json` before making structural or navigation changes. Every page listed in the `navigation` section must have a corresponding MDX file, and vice versa.

### `.mintignore`

Mintlify auto-ignores `.git`, `.github`, `.claude`, `.agents`, `.idea`, `node_modules`, `README.md`, `LICENSE.md`, `CHANGELOG.md`, and `CONTRIBUTING.md`. The project additionally ignores `drafts/` and `*.draft.mdx`.

## Development workflow

### Prerequisites

- Node.js 19 or higher

### Commands

| Command | Purpose |
|---------|---------|
| `npm i -g mint` | Install the Mintlify CLI |
| `mint dev` | Start local preview server at `http://localhost:3000` |
| `mint dev --port <N>` | Use a custom port |
| `mint broken-links` | Validate all internal and external links |
| `npm mint update` | Update the Mintlify CLI to the latest version |

### Development cycle

1. Create a branch for your changes
2. Edit or create MDX files
3. Run `mint dev` and preview at `http://localhost:3000` (hot-reloads on save)
4. Run `mint broken-links` to catch broken references
5. Commit and push — the Mintlify GitHub app auto-deploys on merge to the default branch

## Page format

Every MDX page must include YAML frontmatter:

```mdx
---
title: "Page title"
description: "Brief description for SEO and navigation"
icon: "optional-icon-name"
---

Page content in MDX...
```

- `title` and `description` are required on every page.
- Use `sidebarTitle` in frontmatter when the navigation title should differ from the page title.
- Use `icon` for pages that appear in card layouts.

## Writing conventions

### Voice and style

- Use active voice and second person ("you").
- Keep sentences concise — one idea per sentence.
- Use sentence case for headings.
- Bold UI elements: Click **Settings**.
- Use code formatting for file names, commands, paths, and code references (`docs.json`, `mint dev`).
- Lead with the goal in procedural instructions.
- Use consistent terminology — don't alternate between synonyms for the same concept.

### Code examples

- Always include language identifiers on fenced code blocks.
- Add titles when relevant: `` ```javascript filename.js ```.
- Use realistic parameter values, not `foo`/`bar` placeholders.
- Include error handling in API examples.
- Test all code examples before publishing.

### Mintlify components

Use Mintlify built-in components instead of raw HTML. Common components used in this project:

- **Callouts**: `<Note>`, `<Tip>`, `<Warning>`, `<Info>`, `<Check>`
- **Layout**: `<Steps>`, `<Step>`, `<Tabs>`, `<AccordionGroup>`, `<Accordion>`, `<Columns>`
- **Cards**: `<Card>`, `<CardGroup>`
- **Media**: `<Frame>` (for images with styling)
- **API**: `<ParamField>`, `<ResponseField>`, `<Expandable>`

Full component reference: https://www.mintlify.com/docs/components

### Reusable snippets

Snippets live in the `snippets/` directory and are imported as MDX components:

```mdx
import MySnippet from '/snippets/my-snippet.mdx';

<MySnippet />
```

Files in `snippets/` are not rendered as standalone pages.

### Internal links

- Use relative paths for internal links (e.g., `/essentials/markdown`, `/api-reference/introduction`).
- Never use absolute URLs for internal page references.
- When removing a page, check `docs.json` navigation and all other MDX files for inbound links first.

## Adding a new page

1. Create the `.mdx` file in the appropriate directory with required frontmatter (`title`, `description`).
2. Add the page path (without `.mdx` extension) to the correct group in `docs.json` under `navigation.tabs[].groups[].pages`.
3. Run `mint dev` to verify it renders correctly.
4. Run `mint broken-links` to confirm no broken references.

## API documentation

The project includes an OpenAPI 3.1.0 specification at `api-reference/openapi.json` (a sample Plant Store API). Endpoint pages in `api-reference/endpoint/` reference this spec. Mintlify auto-generates interactive API playgrounds from OpenAPI definitions.

## Git workflow

- Never use `--no-verify` when committing.
- Never skip or disable pre-commit hooks.
- Commit frequently with clear, descriptive messages.
- Create a new branch when no clear branch exists for changes.
- The Mintlify GitHub app auto-deploys changes merged to the default branch.

## What to avoid

- Do not edit `docs.json` without understanding the full navigation structure.
- Do not remove pages without checking for inbound links across all MDX files.
- Do not use HTML when an equivalent Mintlify MDX component exists.
- Do not add pages to navigation that don't have corresponding MDX files.
- Do not skip frontmatter (`title`, `description`) on any MDX file.
- Do not include untested code examples.
- Do not use absolute URLs for internal links.
- Do not make assumptions — ask for clarification when requirements are unclear.
