(sec_myst_basics)=
# MyST Markdown Basics

MyST Markdown is Markdown with extra features for technical documentation. A MyST page is still
plain text: write the content first, then use headings and links to make it easy to read and
navigate.

This tutorial introduces the syntax you need for a first page. It also shows how to add a diagram,
link to a section, add a footnote, and cite a source. The [MyST reference](language-reference.md)
covers these and other features in more detail.

## Write paragraphs and format text

Separate paragraphs with a blank line. Use asterisks for emphasis and backticks for short code or
technical names:

```markdown
Hermesbaby builds documentation from Markdown files.

Use **bold** for emphasis, *italics* for a lighter emphasis, and `inline code` for names.
```

For details, see {ref}`ref_paragraphs` in the reference.

## Add headings

Use `#` for the page title and add more `#` characters for sections. Keep heading levels in order:

```markdown
# Getting Started

## Install Hermesbaby

### Check the installation
```

Each page should have one title. Do not skip a level, such as going from `##` directly to `####`:
the build reports a warning and fails.
See {ref}`ref_headings` for heading syntax and levels.

## Make lists

Use asterisks for unordered lists and numbers for steps:

```markdown
* Source files are plain text.
* Pages can link to one another.

1. Write a page.
2. Build the documentation.
3. Check the rendered result.
```

Indent nested items by two spaces.
See {ref}`ref_lists` for list syntax and variants.

## Make a table

Use a pipe table for short values:

```markdown
| Command | Purpose |
| ------- | ------- |
| `hb html` | Build the documentation |
| `hb html-live` | Preview changes |
```

For details and longer tables, see {ref}`ref_tables`.

## Add links and code blocks

Use standard Markdown links for websites and other pages:

```markdown
[Hermesbaby on PyPI](https://pypi.org/project/hermesbaby/)
[Another page](../12-Glossary/index.md)
```

See {ref}`ref_links` for external, page-relative, and labeled links.

Use backticks for a command or short code snippet. For multiple lines, put the code in a fenced
block and add its language after the opening fence for syntax highlighting:

````markdown
Run `hb html` to build the documentation.

```python
print("Hello, documentation!")
```
````

See {ref}`ref_code` for inline code, fenced blocks, and code-block options.

## Connect pages

When your documentation has more than one page, list child pages in a `{toctree}` on the section's
`index.md`:

````markdown
```{toctree}
:maxdepth: 1

getting-started
reference
```
````

Entries are paths relative to the current file and omit the `.md` extension. A folder's `index.md`
is its entry point. Every page must be listed in a `{toctree}`; otherwise the build fails.
See {ref}`ref_toctree` for toctree options and {ref}`ref_document_structure` for page and folder
structure.

## Add a DrawIO figure

Save the diagram as a `.drawio` file in a `_figures/` folder next to the page, then embed it with
the `{drawio-figure}` directive:

````markdown
```{drawio-figure} _figures/system_overview.drawio

System overview.
```
````

The caption is required if you want to refer to the figure by number. For an exported `.drawio.svg`
file, use `{figure}` instead. Both need draw.io installed on the computer that builds. See {ref}`ref_drawio_figures` and
{ref}`ref_figures` for figure formats and options.

## Link to a section

Add a label immediately before the heading you want to link to, then use `{ref}` where the link
should appear:

````markdown
(sec_installation)=
## Installation

Install Hermesbaby before building the documentation.

See {ref}`sec_installation` for installation instructions.
````

Labels are stable identifiers; use lowercase words separated by underscores. To refer to a figure
by its number, put a label above the figure and use `{numref}`, such as
`` {numref}`fig_system_overview` ``.
See {ref}`ref_cross_references` for label and reference syntax.

## Add a footnote

Put a footnote marker where the extra detail belongs and define its text elsewhere on the page:

```markdown
MyST supports footnotes[^myst-note].

[^myst-note]: Use footnotes for useful asides that would interrupt the main text.
```
See {ref}`ref_footnotes` for footnote syntax and guidance.

## Cite a source

Add a BibTeX entry to `docs/bibliography.bib`:

```bibtex
@online{myst_docs,
  title = {MyST Markdown Documentation},
  author = {{Executable Books Project}},
  year = {2026},
  url = {https://myst-parser.readthedocs.io/}
}
```

Then cite its key in your text with `{cite}`:

```markdown
MyST extends Markdown for technical documentation {cite}`myst_docs`.
```

To display the cited sources on a bibliography page, add the `{bibliography}` directive:

````markdown
```{bibliography}
```
````

This project's [bibliography page](../99-Appendix/04-Bibliography/index.md) is an example. See
{ref}`ref_citations` for citations and bibliography display.

## Quote a passage

Start a line with `>` to format it as a blockquote:

```markdown
> Clear documentation helps readers understand a system.
```

See {ref}`ref_blockquotes` for blockquote syntax.

## Add a callout

Use an admonition to make a note or warning stand out from the surrounding text:

````markdown
```{note}
Run `hb html` to build the documentation.
```

```{warning}
Check the rendered page before publishing.
```
````

See {ref}`ref_admonitions` for callout types and {ref}`ref_directives` for the general directive
syntax.

## Next steps

Build and preview the page with [Hermesbaby](features.md). Once the basics feel familiar, continue
to the [MyST reference](language-reference.md) for more options and examples. Tabs, math, data
tables, and executable code are described in [Extended Features](extended-features.md).
