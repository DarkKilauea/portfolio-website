# AGENTS.md

## Stack and Commands

This site uses **Zola 0.23.6** (`~/.local/bin/zola`) and vanilla CSS (`static/css/style.css`). It has no Node.js toolchain or CSS build step.

- **Validate content, templates, and internal links**: `zola check`
- **Build static output in `public/`**: `zola build`
- **Test the GitHub Pages subpath build locally**: `zola build --base-url "https://example.github.io/portfolio-website"`
- **Run the local dev server at `http://127.0.0.1:1111`**: `zola serve`

Run `zola check && zola build` after you change any template, config file, or frontmatter block.

## Architecture and Content Conventions

- **`zola.toml`** is the Zola 0.23+ config file (replacing `config.toml`):
  - `extra.nav` defines the top navigation bar links.
  - `extra.social_links` defines the contact links on the About page (`/`) and footer.
  - `[markdown.highlighting]` configures syntax highlighting (replacing the legacy `[markdown] highlight_code` keys).
- **Content sections under `content/`**:
  - `content/_index.md` renders the **About / Home (`/`)** page via `templates/index.html`. That template also lists the three newest posts from `blog/_index.md`.
  - `content/portfolio/` renders the **Portfolio timeline (`/portfolio/`)** inline via `templates/portfolio.html`.
    - Projects can be single files (`content/portfolio/<slug>.md`) or page bundles (`content/portfolio/<slug>/index.md` with co-located images).
    - Zola sorts projects newest-first by `date`. Put custom fields under `extra:` (`date_display`, `image`, `image_alt`, `video`, `tags`, `repo_url`, `live_url`). The `video` field takes a YouTube video ID, such as `-brLc8uUeQk`, and renders a click-to-play preview in place of `image`.
  - `content/blog/` renders the **Blog (`/blog/` and `/blog/<slug>/`)** via `templates/blog.html` and `templates/blog-page.html`.
    - Posts use YAML frontmatter (`---`) with `title`, `date`, optional `updated`, `description`, and `taxonomies.tags`.
  - **Adding a section**: Create `content/<section>/_index.md` and add a link to `extra.nav` in `zola.toml`. `templates/section.html` and `templates/page.html` provide default layouts unless `_index.md` sets a custom `template`.

## Zola 0.23+ and GitHub Pages Rules

- **Subpath-safe URLs**: `.github/workflows/deploy.yml` builds the site with `--base-url "${{ steps.pages.outputs.base_url }}"`.
  - In HTML templates, wrap every internal path in `get_url(path=...)`.
  - In Markdown files, use Zola internal links such as `[Portfolio](@/portfolio/_index.md)` instead of bare root paths like `/portfolio/`. This keeps subpath links working and lets `zola check` verify them.
- **Tera v2 template rules in Zola 0.23+**:
  - Zola never defines `page` and `section` at the same time. Guard shared template expressions with `{% if page is defined %}` and `{% if section is defined %}`.
  - Pass the `pat=` keyword argument to `starting_with`, such as `is starting_with(pat="http")`.
  - Tera v2 removes the `| slice` filter. Limit loops with `{% if loop.index <= N %}`.

## Writing and Communication Rules

These rules apply to all writing in this repository and session. They govern site content (`content/**`), documentation, plans, commit messages, pull requests, agent responses, and code or config comments.

### 1. Audience and Plain Language (ASD-STE100)

Write for a junior developer who has general programming knowledge and no familiarity with this repository's history. The core of every post, project card, or document must make sense to a non-technical reader first. Place deeper technical detail after that core summary.

- **Intention over mechanics**: Lead with what the project, post, or code achieves for the user or reader. Name the problem it solves or the failure it prevents before explaining low-level wiring.
- **Active voice and verbs**: Use verb constructions instead of noun constructions ("we analyze the data", not "we conduct an analysis of the data"). Use active voice, simple present tense, and an explicit actor ("Zola builds the feed", not "feed generation is performed").
- **Consistent vocabulary**: Use common words and expand acronyms at first use. Pick one term per concept and never vary wording for stylistic variety. Hedge only as far as the evidence requires.
- **Concrete over abstract**: Show a file path, command, or literal format example (such as `"2025 - Present"`) instead of describing one in the abstract.
- **Short, single-idea sentences**: Put one idea in each sentence. Aim for an average of 15 to 20 words per sentence. Split compound or run-on sentences.
- **Keep every technical fact**: Plain language never drops substance. Error paths, edge cases, invariants, and exact numbers must survive every rewrite.

Example rewrite:
- **Before**: "Configuration of the token rotation mechanism is performed by the runner to ensure continued authentication."
- **After**: "The runner rotates the token every 30 minutes so the agent stays authenticated."

### 2. Strict Punctuation Ban

- **Zero em-dashes (`—`)**: Never use an em-dash in prose, titles, UI text, comments, or responses. When replacing one, delete the clause after it if that clause only adds commentary or repeats the first clause. Split the sentence into two sentences when both clauses carry necessary facts.
- **Zero clause-chaining semicolons (`;`)**: Never join two clauses with a semicolon. Write two separate sentences ending with a period.
- **Zero sentence-chaining colons (`:`)**: Never join two complete sentences with a colon. Use a period instead.

### 3. The Delete Test (No Filler, Restatement, or History)

Every sentence must carry a distinct fact. Delete any sentence, section, or comment that fails this test:

- **No preamble or recap**: Lead responses and artifacts with the outcome. The first sentence answers what happened or what you found. Do not restate the prompt, narrate your steps, or add unrequested closing summaries and next steps.
- **No restating the obvious**: Do not repeat what a heading, title, command, markup tag, or line of code already says.
- **Settled state, not process history**: Write the current design or idea in the present tense as settled fact. Do not include exploration narration ("actually, a simpler approach..."), dated changelog deltas, or issue references outside `git log`.
- **Verified claims only**: Claim only what the code, configuration, or evidence actually does.

### 4. Code, Template, and Config Comments

Err on the side of writing no comment in `templates/`, `static/css/`, `zola.toml`, scripts, and workflows. Delete any comment that restates markup or code, acts as a banner divider (such as `/* Header */`), or documents another file.

Every surviving code or config comment must stay local to the block below it and state only one of these three things:

1. What a template block, helper, or script does and when to use it.
2. Valid and invalid values or formats for a field, with a concrete example when the pattern is not obvious.
3. A non-obvious constraint or behavior, plus the current condition for removing any temporary workaround.
