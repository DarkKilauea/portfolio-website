---
title: "Why I Prefer Simple, Markdown-Driven Static Sites"
date: 2026-11-26
description: "A single-binary static generator and plain Markdown files remove maintenance burden from personal publishing."
taxonomies:
  tags: ["architecture", "web", "tooling"]
---

Complex build pipelines often discourage writing on a personal website. If publishing a note requires fixing broken dependency trees first, you will write fewer notes.

## Optimize for authoring longevity

Plain Markdown files with YAML (YAML Ain't Markup Language) frontmatter last for decades. You can edit them in any text editor, track them in Git, and read them without running a server:

```rust
fn main() {
    let stack = ["markdown", "static-html", "vanilla-css"];
    for layer in stack {
        println!("Built to last: {layer}");
    }
}
```

## What stays simple

1. **Zero runtime dependencies**: A single Zola binary compiles the entire site in under 50 milliseconds.
2. **Vanilla CSS variables**: Light and dark themes work natively in the browser without a CSS preprocessor.
3. **Predictable URLs**: Each file under `content/` maps directly to its published route, such as `content/blog/first-post.md` to `/blog/first-post/`.
