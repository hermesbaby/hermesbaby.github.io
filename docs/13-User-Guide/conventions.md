(sec_authoring_conventions)=
# Conventions

These conventions come from writing and maintaining large engineering documents. They are
**guidelines, not hard rules**: adapt them to your project. The goal is coherence. A reader who
jumps between sections should not feel like they are reading different projects, and a new author
should not have to spend effort on small decisions.

When in doubt, follow the existing file closest to what you are writing.

---

## Folder and File Names

### One `index.md` per Folder

Every chapter folder has a single entry point called `index.md` (or `index.rst` for older sections
written in reStructuredText). Sub-pages live in named sub-folders, each with their own `index.md`.

```text
14-Engineering-Notebooks/
    index.md                      ← entry point
    PRJ-123-Compare-Sensors/
        index.md
        _figures/
    PRJ-150-Evaluate-Database/
        index.md
```

**Why:** The navigation mirrors the folders, every path ends the same way, and a reader who opens
a folder address always gets the right page.

**Alternative:** A short chapter without its own assets can keep its pages side by side in one
folder, as this User Guide does.

### Numbered Prefixes Define Reading Order

Top-level chapters use two-digit numeric prefixes, zero-padded: `01-Introduction-and-Goals`, …,
`12-Glossary`, `99-Appendix`. Sub-folders with sequential content, such as process steps, carry a
prefix as well:

```text
Software-Engineering/
    01-Requirements-Analysis/
    02-Architectural-Design/
    03-Detailed-Design/
```

**Why:** The `{toctree}` controls the rendered order, but file explorers and `git diff` sort
alphabetically. Numeric prefixes keep both views consistent.

**Alternative:** Use plain names for content without a reading order, such as appendix topics.

### Hyphens Between Words in Folder Names

Folder names use Title-Case words joined by hyphens: `Engineering-Notebooks`, `Meeting-Minutes`.

**Why:** Hyphens work in URLs, shell scripts, and git paths on all platforms, unlike spaces.

**Exception:** Folders that describe a software component carry the exact component name, for
example `DataProcessor`. The folder name then doubles as an unambiguous identifier.

### Engineering Notebook Folders Start with the Ticket

An engineering notebook records the work on one ticket. Start its folder name with the ticket ID:
`PRJ-123-Compare-Sensors`.

**Why:** You find the documentation for a ticket from the filesystem and from the ticket ID alone.

### Meeting-Minutes Folders Follow a Date Hierarchy

```text
15-Meeting-Minutes/
    2026-06-Jun/        ← year, month, abbreviation
        2026CW23/       ← ISO calendar week
            index.md
```

**Why:** Chronological nesting keeps the archive navigable over years. The month folder groups the
weeks; the week folder identifies the exact week.

---

## Asset Sub-Folders

All non-text assets live in sub-folders next to the page that uses them, named with a leading
underscore:

| Folder | Contents |
| :-- | :-- |
| `_figures/` | Images (`.png`, `.jpg`, `.svg`), DrawIO files (`.drawio`, `.drawio.svg`), PlantUML files (`.puml`) |
| `_attachments/` | Downloadable files: PDFs, presentations, archives |
| `_listings/` | Code or text files included with `{literalinclude}` or `{include}` |
| `_tables/` | CSV or other structured data used by table directives |

**Why the leading underscore:** It shows at a glance that a folder holds supporting assets, not
pages. Hermesbaby also skips `_attachments/`, `_listings/`, and `_unused/` when it looks for pages,
so Markdown files in there are not mistaken for pages.

```{attention}
`_figures/` and `_tables/` are not skipped. Do not put `.md`, `.rst`, or `.ipynb` files there.
```

**Why next to the page:** A section and its figures move together when the folder structure
changes, and deleting a section removes its figures.

**Alternative for `_attachments/`:** Place a file that several pages use at a higher folder level
rather than duplicating it.

---

## Figure File Names

Figure files use **lowercase words joined by underscores**: `project_timeline.png`,
`bd_system_overview.drawio`.

**Why underscores:** The file name then matches the figure's label, for example
`fig_project_timeline`.

**Why lowercase:** Linux build servers treat `Project_Timeline.png` and `project_timeline.png` as
different files; Windows does not. All-lowercase names avoid broken images after a push.

### Diagram Type Prefixes

A short prefix can name the type of a diagram:

| Prefix | Meaning | Example |
| :-- | :-- | :-- |
| `bd_` | Block diagram | `bd_system_overview.drawio` |
| `cd_` | Component diagram | `cd_data_processor.drawio` |
| `if_` | Interface diagram | `if_measurement_api.drawio` |
| `sd_` | Sequence diagram | `sd_start_measurement.puml` |

**Why:** The prefix groups related files in a large `_figures/` folder. Leave it out where the
folder already provides enough context.

---

## Choosing a DrawIO File Format

| File format | Directive | When to use |
| :-- | :-- | :-- |
| `.drawio.svg` | `{figure}` | Default for a single diagram: visible in the editor and on GitHub |
| `.drawio` | `{drawio-figure}` | Several pages or layers in one file |
| inline `drawio` block | none | Small diagram without caption or cross-reference |

**Why:** One rule per case keeps the sources predictable. See {ref}`ref_drawio_formats` for the
details, and {ref}`ref_svg_links` for diagrams with clickable links.

---

## Labels

### Underscores, Not Hyphens

```markdown
(sec_introduction_and_goals)=    ✓
(sec-introduction-and-goals)=    ✗
```

**Why:** Underscores set labels apart from hyphenated words in the text, and a double-click selects
the whole label in most editors. Hyphens work too; within a project, pick one and be consistent.

### Standard Label Prefixes

Every label begins with a short prefix that tells what it targets:

| Prefix | Used for | Example |
| :-- | :-- | :-- |
| `sec_` | Headings and sections | `(sec_introduction_and_goals)=` |
| `fig_` | Figures and diagrams | `(fig_system_overview)=` |
| `tab_` | Tables | `(tab_release_plan)=` |
| `lst_` | Code and text listings | `(lst_startup_script)=` |
| `def_` | Definitions within the text | `(def_mvp)=` |

Add prefixes for the kinds of content your project has, for example:

| Prefix | Used for | Example |
| :-- | :-- | :-- |
| `feature_` | Product features | `(feature_export)=` |
| `enabler_` | Architectural enablers | `(enabler_data_model)=` |
| `appendix_` | Appendix pages | `(appendix_maturity_stages)=` |
| `svc_` | Service pages | `(svc_product_data_management)=` |

**Why:** A reader understands a reference without looking up the label, and a section and a figure
about the same topic can coexist as `sec_lifecycle_overview` and `fig_lifecycle_overview`.

### All Lowercase, English Words

Labels are in English, even if the document is not:

| Heading (German) | Label |
| :-- | :-- |
| `# Qualitätsziele` | `sec_quality_goals` |
| `# Lösungsstrategie` | `sec_solution_strategy` |

**Why:** Labels are permanent. A label derived from the meaning stays valid when the wording of the
heading changes, so references to it do not need updating.

### Meeting-Minute Labels Encode the Calendar Week

```markdown
(sec_2026CW23)=
# 2026 CW23

(sec_2026CW23_1_MON_architecture_review)=
## Monday — Architecture Review
```

The pattern is `sec_YYYYCWNN_D_DAY_topic`.

**Why:** Meeting minutes are referenced from notebooks and decision records. A label derived from
the date never changes and explains itself.

---

## Toctree Entries

Toctree entries use paths relative to the current file and omit the file extension:

````markdown
```{toctree}
:maxdepth: 2

01-Introduction/index
02-Setup/index
```
````

**Why no extension:** The entry stays valid if a page is converted from reStructuredText to
Markdown.

**Why relative paths:** The section can move without changes. To link to a page in another section,
use a path from the source directory with a leading slash: `/12-Glossary/index`.

---

## Choosing a Table Format

Use a pipe table when every cell fits on one short line. Use `{list-table}` when cells hold several
sentences, lists, or code blocks, or when the lines of a pipe table become too long to read.

**Why:** Pipe tables are easy to read in the source as long as they are small. Each cell must stay
on a single line, which makes long content hard to edit and hard to review. In a `{list-table}`,
each cell can hold any Markdown, and a changed cell shows up as a changed line.

See {ref}`ref_tables` for the syntax of both.

---

## `*` as the Bullet Marker

Unordered list items use `*` (asterisk), not `-` (hyphen).

```markdown
* System Engineering
* Software Engineering
```

**Why:** In a `{list-table}`, `*` starts a row and `-` a cell. With `*` for plain bullets, a `-`
always means a table cell or a list inside one.

**Alternative:** `-` is equally valid Markdown. If a file already uses it throughout, keep it.

---

## Bilingual Headings with `/` Separator

Pages for readers of two languages can show both versions of a heading on one line, English first:

```markdown
# Product Maturity Stages / Produktreifegrade
```

**Why:** The heading appears in the navigation, the page title, and the search results, so readers
of either language recognize it.

**Alternative:** If the whole document must exist in several languages, use
[translations](i18n.md) instead.

---

## Unfinished and Disabled Content

| Situation | Use | Visible to readers |
| :-- | :-- | :-- |
| Content still has to be written | `{todo}` | yes |
| Content exists but should not appear yet | HTML comment | no |
| A page is not part of the navigation yet | `orphan: true` in the front matter | only by its direct address |

**Why the split:** A `{todo}` tells reviewers about a gap, and `{todolist}` collects all of them on
one page. A comment is for text that is ready but on hold; review comments from time to time,
because nobody sees them. A page without `orphan: true` that is missing from every `{toctree}`
fails the build.

See {ref}`ref_todo`, {ref}`ref_html_comments`, and {ref}`ref_frontmatter`.

---

## People, Tickets, and Repositories

Use the roles instead of plain URLs:

```markdown
See {jira}`PRJ-123` for the full specification.                 ✓
See https://jira.example.com/browse/PRJ-123                      ✗
```

**Why:** If a server moves, you change one link pattern instead of every reference. See
{ref}`sec_link_patterns`.

For people, use the user name that the link pattern expects. Add the full name where readers may
not know it: `` {user}`Jane Doe <jdoe>` ``.

---

## Language

Choose one language for the prose of a document, usually the one its main readers work in. Keep
technical identifiers in their original form: class names, API paths, file names, and configuration
keys.

```markdown
Die Klasse `PluginFactory` stellt die Methode `createPlugin(type)` bereit.
```

**Why:** Readers copy identifiers from the documentation into code and back. A translated
identifier matches nothing in the system it describes.

Labels and file names are always in English, whatever the language of the prose.
