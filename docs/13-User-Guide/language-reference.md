(sec_authoring_guide)=
# MyST Markdown Reference

MyST Markdown extends CommonMark with directives, roles, and cross-references for technical
documentation. This page is the reference for everyday syntax. If you are new to MyST, start with
[MyST Markdown Basics](basics.md). Tabs, grids, math, data tables, variables, and executable code
are described in [Extended Features](extended-features.md).

## Reference index

* Pages: {ref}`ref_document_structure`, {ref}`ref_toctree`, {ref}`ref_headings`,
  {ref}`ref_frontmatter`, {ref}`ref_html_comments`
* Text: {ref}`ref_paragraphs`, {ref}`ref_lists`, {ref}`ref_definition_lists`,
  {ref}`ref_blockquotes`, {ref}`ref_footnotes`
* References: {ref}`ref_links`, {ref}`ref_cross_references`, {ref}`ref_citations`,
  {ref}`ref_glossary`
* Figures: {ref}`ref_figures`, {ref}`ref_drawio_figures`, {ref}`ref_uml`
* Tables and code: {ref}`ref_tables`, {ref}`ref_code`
* Callouts: {ref}`ref_admonitions`, {ref}`ref_todo`, {ref}`ref_card`
* Syntax: {ref}`ref_directives`, {ref}`ref_roles`, {ref}`ref_quick_reference`

---

## Pages

(ref_document_structure)=
### Document Structure

Every file is a self-contained page. The minimal skeleton looks like this:

```markdown
(sec_my_section_label)=
# My Page Title

First paragraph of content.
```

(ref_toctree)=
### Table of Contents: `{toctree}`

Every section index file lists its child pages in a `{toctree}` directive:

````markdown
```{toctree}
:maxdepth: 2

01-Introduction/index
02-Setup/index
Reference manual <03-Reference/index>
```
````

Paths are relative to the current file and omit the `.md` extension. The form `Title <path>` shows
another title in the navigation.

| Option | Effect |
| :----- | :----- |
| `:maxdepth: 2` | Number of heading levels shown on the page |
| `:hidden:` | Keeps the entries in the navigation but not on the page |
| `:caption: Text` | Heading above the entries |
| `:numbered:` | Numbers the sections |
| `:titlesonly:` | Shows page titles only |

A page that is missing from every `{toctree}` fails the build, unless its front matter contains
`orphan: true`.

(ref_headings)=
### Headings

Use `#` characters. Each file should have exactly one title (`#`):

```markdown
# Page Title
## Major Section
### Subsection
#### Minor Subsection
```

```{attention}
Do not skip a level, such as going from `##` to `####`. The build reports a warning and fails.
```

(ref_frontmatter)=
### File Front Matter

Front matter is a block of YAML between `---` lines at the very top of a file. It is optional:

```yaml
---
orphan: true
---
```

`orphan: true` marks a page that is intentionally not part of any `{toctree}`, such as a draft.

(ref_html_comments)=
### Comments

HTML comments hide editorial notes or disabled content, including whole directives:

````html
<!--
```{todo}
Add an example project walkthrough.
```
-->
````

For a single line, start it with `%`:

```markdown
% This line does not appear in the output.
```

---

## Text

(ref_paragraphs)=
### Paragraphs and Inline Formatting

Separate paragraphs with a blank line.

| Effect | Syntax | Result |
| :----- | :----- | :----- |
| Bold | `**text**` | **text** |
| Italic | `*text*` | *text* |
| Inline code | `` `code` `` | `code` |
| Subscript | `` H{sub}`2`O `` | H{sub}`2`O |
| Superscript | `` m{sup}`2` `` | m{sup}`2` |
| Keyboard key | `` {kbd}`Ctrl+S` `` | {kbd}`Ctrl+S` |
| Abbreviation | `` {abbr}`SoI(System of Interest)` `` | {abbr}`SoI(System of Interest)` |

Use inline code for identifiers, file names, configuration keys, and technical terms. The full form
of an abbreviation appears when the reader points at it.

Hermesbaby replaces a few character sequences in running text, for example `(c)` with (c), `+-`
with +-, and `--` with a dash. Put the text in backticks to keep it unchanged.

(ref_lists)=
### Lists

```markdown
* Engineering disciplines
  * System Engineering
  * Software Engineering
* Management disciplines

1. Define the system boundary
2. Identify stakeholders

* [x] Done
* [ ] Not yet done
```

Indent with two spaces to nest an item under `*`, and with three spaces under `1.`. Two levels are
usually enough; deeper content is often better as a subsection.

(ref_definition_lists)=
### Definition Lists

For term and definition pairs within a page:

```markdown
`method_name(arg)`
: What the method returns or does.

`another_method()`
: Another definition. It can span
  multiple lines.
```

(ref_blockquotes)=
### Blockquotes

```markdown
> A system is an arrangement of parts or elements that together exhibit behavior
> or meaning that the individual parts do not.
> (Quote from {cite}`example_source`)
```

(ref_footnotes)=
### Footnotes

Place a marker in the text and define the note anywhere in the file:

```markdown
This concept[^fn1] is important.

[^fn1]: Full explanation of the concept.
```

The note appears at the bottom of the page. Use footnotes for details that would interrupt the main
text.

---

## Links and references

(ref_links)=
### External and Page-Relative Links

```markdown
[Link text](https://example.com)
[Another page](../other-folder/index.md)
[](../other-folder/index.md)
<https://mystmd.org>
```

An empty link text shows the title of the target page. A web address without brackets becomes a
link as well.

To link to a page by its path from the source directory, use `{doc}`:

```markdown
See {doc}`/12-Glossary/index` for all terms.
```

To offer a file for download, use `{download}`:

```markdown
Get the {download}`specification <_attachments/spec.pdf>`.
```

(ref_cross_references)=
### Cross-Reference Labels

Put a **label** directly above the heading or element you want to refer to:

```markdown
(sec_contribution_guide)=
## Contribution Guide
```

Then refer to it from any page:

| Syntax | Result |
| :----- | :----- |
| `` {ref}`sec_contribution_guide` `` | Link with the section title or caption as text |
| `` {ref}`how to contribute <sec_contribution_guide>` `` | Link with your own text |
| `` {numref}`fig_my_diagram` `` | Link with the number, such as "Fig. 3" |
| `` {numref}`Diagram %s <fig_my_diagram>` `` | Link with your own text around the number |

`{numref}` works for figures, tables, and code blocks. The target needs a caption. An unknown label
fails the build.

```{attention}
Links to a heading by its text, such as `[link](#contribution-guide)`, do not work. Use a label.
```

See [Conventions](conventions.md) for the naming of labels, and {ref}`sec_other_documents` for links
into other documents.

(ref_link_roles)=
### Tickets, People, and Repositories

| Role | Example | Links to |
| :-- | :-- | :-- |
| `{jira}` | `` {jira}`PRJ-123` `` | A ticket in Jira |
| `{issue}` | `` {issue}`42` `` | A ticket in another issue tracker |
| `{user}` | `` {user}`jdoe` `` | The profile of a person |
| `{repo}` | `` {repo}`my-org/my-repo` `` | A repository |
| `{job}` | `` {job}`my-org/my-repo` `` | A build job |

The text appears exactly as you write it. To show something else, put the target in angle brackets:
`` {user}`Jane Doe <jdoe>` ``. Where the links point to is set in {ref}`sec_link_patterns`.

(ref_glossary)=
### Glossary

Define terms in a `{glossary}` directive:

````markdown
```{glossary}
Digital Twin
    A digital representation of a physical object.

Data Model
    The structure of the stored data. See also {term}`Digital Twin`.
```
````

Link to a term from any page:

```markdown
The {term}`Digital Twin` is updated daily. All {term}`digital twins <Digital Twin>` are stored.
```

(ref_citations)=
### Citations and Bibliography

Store BibTeX entries in `docs/bibliography.bib`, or in several files under `docs/bibliography/`.
Cite an entry by its key:

| Syntax | Result |
| :----- | :----- |
| `` {cite}`arc42` `` or `` {cite:p}`arc42` `` | {cite:p}`arc42` |
| `` {cite:t}`arc42` `` | {cite:t}`arc42` |

Hermesbaby generates the label in the brackets. To choose it yourself, add the field `label` or
`shorthand` to the entry. `label` takes precedence:

```bibtex
@misc{sla,
  title  = {Service Level Agreement},
  author = {Example Author},
  year   = {2026},
  label  = {SLA}
}
```

This entry is cited as `[SLA]`.

To display the cited works, add one page with the `{bibliography}` directive to the toctree:

````markdown
# Bibliography

```{bibliography}
```
````

For an example, see [this project's bibliography page](../99-Appendix/04-Bibliography/index.md).

---

## Figures and diagrams

All images live in a `_figures/` folder next to the page. Embed them with a directive, not with
plain Markdown image syntax: a directive gives you a caption, a number, and layout options.

(ref_figures)=
### `{figure}` — Images

````markdown
(fig_my_diagram)=
```{figure} _figures/my_diagram.png
:align: center
:width: 80%

Caption text that appears below the image.
```
````

The label above the directive lets you refer to the figure:

```markdown
As shown in {numref}`fig_my_diagram`, the system has three layers.
```

| Option | Example | Effect |
| :----- | :------ | :----- |
| `:align:` | `center` | Horizontal alignment (`left`, `center`, `right`) |
| `:width:` | `80%` or `15cm` | Rendered width |
| `:scale:` | `60%` | Scale relative to original size |
| `:alt:` | `A graph` | Text for screen readers |
| `:name:` | `fig_my_name` | Label, alternative to the line `(label)=` |
| `:class:` | `inline-svg` | Embeds an SVG into the page, see {ref}`ref_svg_links` |

(ref_drawio_figures)=
### DrawIO Diagrams

(ref_drawio_formats)=
#### File formats

```{important}
Every format needs draw.io on the computer that builds. Hermesbaby also exports `.drawio.svg` and
`.drawio.png` files again from the diagram stored inside them.
```

| Aspect | `.drawio.svg` | `.drawio` | `.drawio.png` |
| ------ | :-----------: | :-------: | :-----------: |
| Directive | `{figure}` | `{drawio-figure}` | `{figure}` |
| Preview in the editor and on GitHub | yes | with an extension only | yes |
| Several pages or layers | first page only | selectable | first page only |
| Changes readable in git | as XML | as XML | no |

`.drawio.svg` is the best default. Use `.drawio` when one file holds several pages or layers. Use
`.drawio.png` only when another tool requires a PNG file.

#### `{drawio-figure}`

````markdown
(fig_architecture_overview)=
```{drawio-figure} _figures/architecture.drawio
:page-name: Overview
:width: 90%

Architecture overview.
```
````

All options of `{figure}` work here too, plus these:

| Option | Example | Effect |
| :----- | :------ | :----- |
| `:page-name:` | `Overview` | Page of the file, by name |
| `:page-index:` | `1` | Page of the file, by number, starting at 0. Not together with `:page-name:` |
| `:layer-selection:` | `0,2` | Shows only these layers, starting at 0 |
| `:transparency:` | `true` | Transparent background |
| `:export-scale:` | `200` | Export scale in percent |
| `:export-width:`, `:export-height:` | `800` | Export size in pixels |
| `:format:` | `png` | `svg`, `png`, `jpg`, or `pdf`. Default for HTML is `svg`; PDF builds always use `pdf` |

`{drawio-image}` takes the same options but has no caption and no number.

(sec_inline_drawio_diagrams)=
#### Inline DrawIO Diagrams

You can also store the diagram in the page itself, in a fenced block with the language `drawio`:

````markdown
```drawio locked height=300
<mxfile host="app.diagrams.net">
  <diagram id="example" name="Architecture">
    <mxGraphModel>
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```
````

The optional words `locked` and `height=N` control the VS Code editor only; they do not change the
published diagram. Only the first page of a diagram is rendered. Inline diagrams have no caption, no
number, and no label.

(ref_svg_links)=
#### Diagrams with Clickable Links

By default, a diagram appears as an image, and links inside it do nothing. Add
`:class: inline-svg` to embed the diagram into the HTML page. Its links then work:

````markdown
```{drawio-figure} _figures/navigation.drawio
:class: inline-svg

Click a component to open its description.
```
````

This works for `{drawio-figure}` and for `{figure}` with any SVG file.

(ref_uml)=
### PlantUML Diagrams

Embed a `.puml` file, or write the diagram in the page:

````markdown
(fig_login_sequence)=
```{uml} _figures/login.puml
:caption: Login sequence
:width: 80%
```

```{uml}
:caption: Login sequence

@startuml
User -> System: log in
@enduml
```
````

See {ref}`sec_graphviz` for Graphviz and {ref}`sec_mermaid` for Mermaid.

---

(ref_tables)=
## Tables

### Pipe Tables

Use a pipe table when every cell fits on one short line. Colons in the separator row set the
alignment:

```markdown
| Name | Status | Count |
| :--- | :----: | ----: |
| Alpha | active | 42 |
| Beta | draft | 7 |
```

| Alignment | Separator | Typical use |
| :-------- | :-------- | :---------- |
| Left | `:---` | Text, names |
| Center | `:---:` | Status values, icons |
| Right | `---:` | Numbers |

Without colons, columns are centered in the HTML output. The cells of a `{list-table}` are always
centered there.

To add a caption and a number, wrap the table in a `{table}` directive:

````markdown
(tab_modules)=
```{table} Modules and their status
| Name | Status |
| :--- | :----: |
| Alpha | active |
```
````

### `{list-table}` Directive

Use `{list-table}` for long cells, or cells with lists and code blocks:

````markdown
(tab_versions)=
```{list-table} Versions
:header-rows: 1

* - Version
  - Change
* - 1.0
  - Initial release
* - 1.1
  - * Added appendix
    * Corrected figures
```
````

Each row starts with `* -`; further cells start with `-`, indented by two spaces. The text after
the directive name is the caption; you can leave it out.

For tables from CSV or Excel files and for sortable tables, see {ref}`sec_data_tables`.

---

(ref_code)=
## Code

### Fenced Code Blocks

Use three backticks and the language:

````markdown
```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```
````

Common languages are `python`, `bash`, `json`, `yaml`, `xml`, `cpp`, `javascript`, `sql`, `console`,
`robot`, and `text`. Use `text` for a block without highlighting. The HTML output has a copy button
on every block.

### `{code-block}` Directive

The directive adds line numbers, highlighted lines, and a caption:

````markdown
(lst_greeting)=
```{code-block} python
:linenos:
:emphasize-lines: 2
:caption: A greeting

def greet(name):
    return f"Hello, {name}!"
```
````

### Code from a File

`{literalinclude}` shows a source file, or a part of it:

````markdown
```{literalinclude} _listings/startup.py
:language: python
:lines: 10-25
:caption: Startup script
```
````

### Nesting Code Inside Directives

If a code block appears inside a directive, use more backticks for the outer fence:

`````markdown
````{note}
Here is an example:

```python
print("hello")
```
````
`````

---

(ref_admonitions)=
## Callouts

### Admonitions

````markdown
```{note}
Run `hb html` to build the documentation.
```
````

| Type | Use for |
| :--- | :------ |
| `{note}` | Neutral supplemental information |
| `{hint}`, `{tip}` | Helpful advice |
| `{important}` | Information the reader must not overlook |
| `{seealso}` | Related reading |
| `{attention}`, `{caution}` | Something that needs care |
| `{warning}` | Actions that could cause problems |
| `{danger}`, `{error}` | Irreversible or destructive actions |

Admonitions can contain any MyST content: lists, code blocks, and other directives.

For your own title, use `{admonition}` and set the style with `:class:`:

````markdown
```{admonition} Build Environment
:class: warning

Record the commit ID of the source code at build time.
```
````

(ref_todo)=
### Editorial Placeholders: `{todo}`

Use `{todo}` to mark content that still needs to be written:

````markdown
```{todo}
Describe the release branching strategy.
```
````

`{todolist}` collects all todos of the project on one page:

````markdown
```{todolist}
```
````

Todos appear in every build, including published ones. The directive has no title: text after
`{todo}` becomes part of the content.

(ref_card)=
### Cards

`{card}` draws a bordered box. The text after the name is the title and is optional:

````markdown
```{card} Preview
This is a preview. It has not been approved yet.
```
````

---

## Syntax of extensions

(ref_directives)=
### Directives

A directive is a fenced block with a name in curly braces:

````markdown
```{directive-name} argument
:option-key: option-value

Content (optional).
```
````

The **argument** goes on the same line as the name. **Options** are `:key: value` lines directly
after the opening fence. The **content** follows after a blank line.

Directives also work with colons instead of backticks. This is useful when the content contains
code blocks:

`````markdown
:::{note}
Here is an example:

```python
print("hello")
```
:::
`````

(ref_roles)=
### Roles

A role works like a directive within a line of text:

```text
{role-name}`content`
```

You can define your own roles, see {ref}`sec_custom_extensions`.

---

(ref_quick_reference)=
## Quick Reference

| Element | Syntax |
| :--- | :--- |
| Bold, italic, code | `**text**`, `*text*`, `` `code` `` |
| Section or figure label | `(sec_name)=`, `(fig_name)=` |
| Link to a label | `` {ref}`sec_name` `` |
| Link with a number | `` {numref}`fig_name` `` |
| Link to a page | `[text](path/index.md)`, `` {doc}`/path/index` `` |
| Download | `` {download}`file.pdf` `` |
| Glossary term | `` {term}`Term` `` |
| Abbreviation | `` {abbr}`ABC(Full Name)` `` |
| Citation | `` {cite}`key` `` |
| Ticket, person, repository | `` {jira}`PRJ-1` ``, `` {user}`jdoe` ``, `` {repo}`org/name` `` |
| Keyboard key | `` {kbd}`Ctrl+C` `` |
| Footnote | `[^key]` and `[^key]: text` |
| Navigation | ` ```{toctree} ` |
| Image with caption | ` ```{figure} path ` |
| DrawIO diagram | ` ```{drawio-figure} path ` |
| PlantUML diagram | ` ```{uml} path ` |
| Table with rich cells | ` ```{list-table} ` |
| Code with options | ` ```{code-block} python ` |
| Code from a file | ` ```{literalinclude} path ` |
| Glossary | ` ```{glossary} ` |
| Bibliography | ` ```{bibliography} ` |
| Callout | ` ```{note} `, ` ```{warning} `, … |
| Callout with own title | ` ```{admonition} Title ` |
| Placeholder | ` ```{todo} ` |
| Box | ` ```{card} Title ` |
| Definition list | `term`, then `: definition` |
| Blockquote | `> text` |
| Comment | `<!-- text -->`, `% text` |
