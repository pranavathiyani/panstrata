# Contributing to PanStrata

Thanks for your interest. PanStrata is a small, focused tool, but external contributions are welcome where they fit the scope.

## Scope

PanStrata is a **visualization** layer for pre-computed pan-genome results. It does not run alignments, infer phylogenies, or annotate genomes. Pull requests that expand this scope will be redirected to a separate tool.

In-scope contributions:

- New parsers for pan-genome tool outputs (PIRATE, PPanGGOLiN, Anvi'o, etc.)
- Additional annotation layers loaded from user-supplied TSV
- Performance improvements to canvas rendering
- Bug fixes
- Documentation improvements
- Translations of in-app help text

Out-of-scope:

- Sequence alignment, BLAST, structural prediction
- Phylogenetic inference
- HGT detection, GWAS, ancestral reconstruction
- Server-side processing of any kind

## How to contribute

1. Open an issue first to discuss the change. This saves you time if the idea is out-of-scope.
2. Fork the repository and create a feature branch.
3. Keep changes small and focused on one concern per pull request.
4. Update relevant documentation (`docs/`, `CHANGELOG.md`, in-app help drawer text).
5. Verify the tool still loads correctly with all three example datasets.
6. Submit the pull request describing what changed and why.

## Code style

PanStrata is a single HTML file. Keep it that way. New JavaScript should follow the existing style:

- 2-space indentation
- No build step, no transpilation, no bundlers
- Vendored CDN dependencies pinned to specific versions
- CSS variables for all colors and theme values
- Comments explaining non-obvious logic, not restating what the code does

## Reporting bugs

Use the bug report template in `.github/ISSUE_TEMPLATE/`. Include:

- Browser and version
- A minimal CSV that reproduces the issue (anonymise if needed)
- Expected and actual behaviour
- A screenshot if visual

## License

Contributions are released under the project MIT license.
