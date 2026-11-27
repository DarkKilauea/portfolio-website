# Draft portfolio entries

Zola builds only `content/`, so nothing in this folder publishes. Move a file into `content/portfolio/` to put it on the timeline. Each file already matches the frontmatter that `templates/portfolio.html` reads.

Run `zola check && zola build` after you move files in.

## Entries that need a decision before publishing

| File | Open question |
| --- | --- |
| `icore-tto.md` | End year is inferred from dependency versions. Confirm the real span. |
| `scratchpost.md` | The local checkout has no source files, so the description rests on the Subversion tree layout. |
| `granite.md` | Only the integer type and its tests survive locally. Confirm nothing larger existed. |
| `milton.md` | The repository holds a README and an architecture diagram only. |
| `guaren-rts-design.md` | Design documents plus an engine skeleton, not a finished game. |
| `atlanotes.md` | Shared code base. The entry names the collaboration and scopes your work. |
| `caudio.md` | Uses the upstream repository URL, since you co-authored rather than owned it. |

## Links to verify

An HTTP check from the machine that wrote these drafts returned 404 for every GitHub and Bitbucket URL, including repositories that are known to be public. Treat that result as a blocked request rather than a dead link, and confirm each URL in a browser.

The Bitbucket remotes may be private or gone. Check each before publishing:

- `https://bitbucket.org/dark_kilauea/regsimulator`
- `https://bitbucket.org/dark_kilauea/synchronization`
- `https://bitbucket.org/dark_kilauea/radiantflux`
- `https://bitbucket.org/dark_kilauea/rawdatasavemanager`
- `https://bitbucket.org/dark_kilauea/ircbot`
- `https://bitbucket.org/dark_kilauea/darkkilauea-website-gae`

## Date corrections for published entries

- `content/portfolio/irrlicht-particle-affectors.md` says 2015. The patch set in `D:\Development\irrlicht-modified` is titled "Beta 2" for Irrlicht 1.4.1 and carries a 2008 copyright.
- `content/portfolio/into-the-heavens.md` lists Java, game development, and compilers. The local tree also has an Android target and an `ITHScript.udl` interface definition.

## Scanned but not drafted

These are yours but too small for a timeline entry: `Janus` (scaffolded ASP.NET Core and React app), `QSharpApplication1` (single Q# sample), `InterviewPractice` (interview exercises), `CheckHash` (WinForms hashing tool), `EmbossImage` (WinForms emboss tool), `osgjsconv` (model converter CLI), `Gauss` (Godot lighting test scene), `moul_custom` (one Myst Online terrain test), and `research` (idea and spec workspace).
