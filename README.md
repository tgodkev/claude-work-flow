# Figma → PocketBase → SvelteKit: AI-Powered Build Workflow

A setup guide for using Claude Code + MCP servers to pull designs from Figma, copy from Google Docs, structure content in PocketBase as a headless CMS, and generate SvelteKit pages with reusable components.

---

## Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────┐
│  Figma MCP   │     │ Google Drive │     │  PocketBase MCP  │
│              │     │     MCP      │     │                  │
│ • Structure  │     │ • Page copy  │     │ • Create schemas │
│ • Images     │     │ • Section    │     │ • CRUD records   │
│ • Tokens     │     │   content    │     │ • Upload media   │
└──────┬───────┘     └──────┬───────┘     └────────┬─────────┘
       │                    │                      │
       └────────────────────┼──────────────────────┘
                            │
                    ┌───────▼────────┐
                    │  Claude Code   │
                    │                │
                    │ Orchestrates:  │
                    │ 1. Read design │
                    │ 2. Read copy   │
                    │ 3. Model CMS   │
                    │ 4. Gen code    │
                    └───────┬────────┘
                            │
                    ┌───────▼────────┐
                    │   SvelteKit    │
                    │   Project      │
                    │                │
                    │ • Routes       │
                    │ • Components   │
                    │ • PB client    │
                    └────────────────┘
```

**Where to run this:** Claude Code (terminal) is the better fit here. This is a developer workflow involving code generation, file operations, and chained MCP calls. Cowork is built for non-coding tasks. You can use either, but Claude Code gives you more control and you're already comfortable in CLI.

---

## Step 1: Install the MCP Servers

You need three MCP connections. Run these in your terminal:

### Figma MCP (Official Remote Server)

This is the easiest — Figma hosts it, no local install needed:

```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

After adding, type `/mcp` in Claude Code, select `figma`, and authenticate. This gives Claude access to your Figma files via link or desktop selection.

**Alternative — if you need image exports (recommended):**

The official server is great for structure/tokens but the community `rui-branco/figma-mcp` server is better for exporting actual frame images:

```bash
cd ~/.config
git clone https://github.com/rui-branco/figma-mcp.git
cd figma-mcp && npm install
node setup.js  # will prompt for your Figma Personal Access Token
```

Then register it:

```bash
claude mcp add --transport stdio figma-images -- node $HOME/.config/figma-mcp/index.js
```

> **Tip:** You can run BOTH — use the official for design context/tokens and the community one for image exports.

### Google Drive MCP

Google Drive is available as a built-in connector in Claude Desktop/Cowork. For Claude Code, use the Google Drive MCP:

```bash
claude mcp add --transport http gdrive https://mcp.google.com/drive
```

Authenticate when prompted. This lets Claude read Google Docs content directly.

**Alternative — simpler approach:** If MCP auth is fiddly, you can also just share the Google Doc link and have Claude fetch it via the Docs API, or export the doc as `.txt`/`.md` into your project folder so Claude Code can read it locally. For a repeatable workflow, the MCP route is cleaner.

### PocketBase MCP

The best option for full CRUD + file uploads is `@mabeldata/pocketbase-mcp`:

```bash
# Install via Smithery (easiest)
npx -y @smithery/cli install @mabeldata/pocketbase-mcp --client claude
```

Or manually:

```bash
git clone https://github.com/mabeldata/pocketbase-mcp.git
cd pocketbase-mcp
npm install && npm run build
```

Then register with Claude Code:

```bash
claude mcp add-json "pocketbase" '{
  "command": "node",
  "args": ["/path/to/pocketbase-mcp/build/index.js"],
  "env": {
    "POCKETBASE_API_URL": "http://127.0.0.1:8090",
    "POCKETBASE_ADMIN_TOKEN": "<YOUR_ADMIN_TOKEN>"
  }
}'
```

> **Get your admin token:** Go to PocketBase Admin UI → Settings → API Keys and generate one.

**Simpler alternative** — `@fadlee/pocketbase-mcp` (18 tools, zero config):

```bash
# Just add to Claude Desktop config or run directly:
npx @fadlee/pocketbase-mcp
```

### Verify Everything

```bash
# In Claude Code, check all servers are connected:
/mcp
```

You should see `figma`, `gdrive` (or your Google connector), and `pocketbase` all green.

---

## Step 2: PocketBase Schema Design

Before running the workflow, you need a content model in PocketBase. Here's a schema designed for a headless CMS powering client sites where Figma pages map to site pages:

### Collections

```
pages
├── slug (text, unique)
├── title (text)
├── meta_description (text)
├── og_image (file)
├── status (select: draft | published)
├── sort_order (number)
└── sections (relation → sections, multiple)

sections
├── page (relation → pages)
├── type (select: hero | text_block | cta | feature_grid | testimonials | gallery | faq | contact_form)
├── sort_order (number)
├── heading (text)
├── subheading (text)
├── body (editor/rich text)
├── media (relation → media, multiple)
├── cta_text (text)
├── cta_url (url)
└── config (json — flexible props per section type)

media
├── file (file)
├── alt_text (text)
├── caption (text)
├── source (select: figma | upload | stock)
└── figma_node_id (text — tracks origin for re-exports)

components
├── name (text, unique)
├── type (select: header | footer | nav | sidebar | cta_banner)
├── content (json — structured props)
├── media (relation → media, multiple)
└── is_global (bool — true = appears on every page)
```

> **Why this structure:** The `sections` collection is the workhorse. Each section type maps to a Svelte component. The `config` JSON field gives you flexibility for type-specific props (e.g., a `feature_grid` might have `{ columns: 3, icon_style: "outlined" }`). The `components` collection handles global elements like headers/footers that appear across all pages.

You don't need to create these manually — the workflow below has Claude do it via the PocketBase MCP.

---

## Step 3: The Workflow (What to Prompt)

Here's the actual workflow broken into phases. You can run these as separate prompts in Claude Code, or chain them in a single session.

### Phase 1: Extract Design Structure from Figma

```
Look at this Figma file: [paste Figma URL]

For each page in the file:
1. List all top-level frames (these are the site pages)
2. For each frame, identify the sections (hero, content blocks, CTAs, etc.)
3. Export each section as a PNG image to ./figma-exports/
4. Extract any design tokens (colors, fonts, spacing) used

Output a JSON manifest at ./figma-exports/manifest.json mapping:
- page name → sections → exported image paths + section types
```

**What this produces:** A `manifest.json` that maps the Figma structure to your content model, plus exported images for each section.

### Phase 2: Extract Copy from Google Docs

```
Read the Google Doc at: [paste Google Doc link or path]

The doc contains website copy organized by page. Parse it and map the content
to the page/section structure from ./figma-exports/manifest.json.

Output a JSON file at ./content/copy-map.json that maps:
- page → section → { heading, subheading, body, cta_text, cta_url }

Flag any sections in the Figma manifest that don't have matching copy.
```

### Phase 3: Create PocketBase Schema + Seed Content

```
Using the PocketBase MCP, connect to my local instance at http://127.0.0.1:8090.

1. Create the following collections if they don't exist:
   - pages (slug, title, meta_description, og_image, status, sort_order, sections)
   - sections (page, type, sort_order, heading, subheading, body, media, cta_text, cta_url, config)
   - media (file, alt_text, caption, source, figma_node_id)
   - components (name, type, content, media, is_global)

2. Upload all images from ./figma-exports/ to the media collection,
   tagging each with source="figma" and the figma_node_id.

3. Create page records from the manifest.

4. Create section records from the copy-map, linking to the correct
   page and media records.

5. Identify repeated elements across pages (header, footer, nav)
   and create them as global components.
```

### Phase 4: Generate SvelteKit Code

```
Now generate the SvelteKit project structure. Use:
- Svelte 5 runes syntax ($state, $derived, $effect, snippets)
- TypeScript for all files
- Tailwind CSS for styling
- PocketBase JS SDK for data fetching

Create:

1. src/lib/pb.ts — PocketBase client singleton
2. src/lib/types.ts — TypeScript types matching the PB schema
3. src/lib/components/ — A Svelte component for each section type:
   - Hero.svelte
   - TextBlock.svelte
   - CtaBanner.svelte
   - FeatureGrid.svelte
   - Testimonials.svelte
   - Gallery.svelte
   - Faq.svelte
   - ContactForm.svelte
4. src/lib/components/global/ — Global components:
   - Header.svelte
   - Footer.svelte
   - Nav.svelte
5. src/lib/components/SectionRenderer.svelte — dynamic component
   that maps section.type to the correct component
6. src/routes/[slug]/+page.server.ts — loads page + sections + media from PB
7. src/routes/[slug]/+page.svelte — renders sections via SectionRenderer
8. src/routes/+page.server.ts — homepage (slug = "home")
9. src/routes/+layout.svelte — wraps pages with Header/Footer

Use the design tokens from Phase 1 to set up tailwind.config.ts
with the correct colors, fonts, and spacing scale.

Reference the actual content structure in PocketBase to ensure
the components match the data shape.
```

---

## Step 4: Save as a Reusable Skill (Optional but Powerful)

Once you've run through this once and refined the output, save it as a Claude Code skill so you can reuse it per-client:

Create this file in your project or global config:

```
~/.claude/skills/figma-to-sveltekit.md
```

```markdown
# Figma to SvelteKit Site Builder

## Trigger
When the user provides a Figma file URL and a Google Doc with copy,
build a complete SvelteKit site backed by PocketBase as a headless CMS.

## Steps
1. Use the Figma MCP to extract page structure, section hierarchy, and images
2. Use Google Drive MCP (or local file) to extract and map copy
3. Use PocketBase MCP to create collections, upload media, and seed content
4. Generate SvelteKit project with Svelte 5, TypeScript, and Tailwind
5. Create reusable section components and a dynamic SectionRenderer
6. Identify global components (header, footer, nav) and extract them
7. Set up data loading from PocketBase in +page.server.ts files

## Conventions
- Svelte 5 runes syntax only (no stores, no $: reactive)
- TypeScript everywhere
- Tailwind CSS only (no inline styles, no plain CSS)
- PocketBase JS SDK for all data access
- Section types: hero, text_block, cta, feature_grid, testimonials, gallery, faq, contact_form
- All images go through PocketBase media collection
- Components in src/lib/components/, global components in src/lib/components/global/
```

Then for each new client site, your prompt is just:

```
New client site. Figma: [URL]. Copy doc: [URL or path].
Use the figma-to-sveltekit skill.
```

---

## Project Folder Structure (What You End Up With)

```
client-site/
├── figma-exports/
│   ├── manifest.json
│   └── sections/
│       ├── home-hero.png
│       ├── home-features.png
│       └── ...
├── content/
│   └── copy-map.json
├── src/
│   ├── lib/
│   │   ├── pb.ts
│   │   ├── types.ts
│   │   └── components/
│   │       ├── Hero.svelte
│   │       ├── TextBlock.svelte
│   │       ├── CtaBanner.svelte
│   │       ├── FeatureGrid.svelte
│   │       ├── Testimonials.svelte
│   │       ├── Gallery.svelte
│   │       ├── Faq.svelte
│   │       ├── ContactForm.svelte
│   │       ├── SectionRenderer.svelte
│   │       └── global/
│   │           ├── Header.svelte
│   │           ├── Footer.svelte
│   │           └── Nav.svelte
│   └── routes/
│       ├── +layout.svelte
│       ├── +page.server.ts          # homepage
│       ├── +page.svelte
│       └── [slug]/
│           ├── +page.server.ts      # dynamic pages
│           └── +page.svelte
├── tailwind.config.ts               # tokens from Figma
├── svelte.config.js
└── package.json
```

---

## Realistic Expectations

**What works well right now:**
- Extracting Figma structure, tokens, and images via MCP
- Generating SvelteKit boilerplate and component shells
- Creating PocketBase schemas and seeding records
- Mapping copy to sections

**What still needs manual polish:**
- Visual fidelity — Claude interprets the design _structure_ well but pixel-perfect CSS from Figma alone isn't there yet. You'll need to tweak Tailwind classes against the exported PNGs.
- Complex interactions — carousels, animated heroes, parallax sections will need manual implementation after the scaffolding is generated.
- Image optimization — exported Figma PNGs should be run through your normal optimization pipeline before going to production.
- Responsive variants — Claude will generate responsive layouts but you'll want to QA against breakpoints.

**Where you save the most time:**
The biggest win isn't one perfect generation — it's eliminating the repetitive scaffolding across Zimmer's client sites. If every client site follows the same Figma page → PocketBase sections → SvelteKit components pattern, you're turning what used to be hours of boilerplate into a 5-minute prompt.

---

## Quick Reference: MCP Commands

| Server | Add Command | Auth |
|--------|------------|------|
| Figma (official remote) | `claude mcp add --transport http figma https://mcp.figma.com/mcp` | OAuth via `/mcp` menu |
| Figma (image exports) | `claude mcp add --transport stdio figma-images -- node ~/.config/figma-mcp/index.js` | Personal Access Token |
| Google Drive | Built-in connector in Claude Desktop, or `claude mcp add --transport http gdrive` | OAuth |
| PocketBase | `npx -y @smithery/cli install @mabeldata/pocketbase-mcp --client claude` | Admin API token |
