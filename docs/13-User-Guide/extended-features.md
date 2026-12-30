(sec_extended_features)=
# Extended Features

Hermesbaby contains many Sphinx extensions that work without any setup. This page shows what they
offer beyond the [MyST reference](language-reference.md). At the end you find the
{ref}`features that do not work in Markdown <sec_known_limitations>`.

```{note}
Tabs, dropdowns, grids, and sortable tables are made for HTML. Check the result if you also publish
a PDF.
```

## Layout

(sec_tabs)=
### Tabs

`````markdown
````{tab-set}
```{tab-item} Linux
Run `source .venv/bin/activate`.
```
```{tab-item} Windows
Run `.venv\Scripts\activate.bat`.
```
````
`````

Result:

````{tab-set}
```{tab-item} Linux
Run `source .venv/bin/activate`.
```
```{tab-item} Windows
Run `.venv\Scripts\activate.bat`.
```
````

### Collapsible Text

````markdown
```{dropdown} Show the details
This text is hidden until the reader opens it.
```
````

Result:

```{dropdown} Show the details
This text is hidden until the reader opens it.
```

### Grids of Cards

The number after `{grid}` is the number of columns:

`````markdown
````{grid} 2
```{grid-item-card} Writing
Pages, figures, and references.
```
```{grid-item-card} Building
HTML, PDF, and text.
```
````
`````

Result:

````{grid} 2
```{grid-item-card} Writing
Pages, figures, and references.
```
```{grid-item-card} Building
HTML, PDF, and text.
```
````

### Badges, Buttons, and Icons

| Syntax | Result |
| :----- | :----- |
| `` {bdg-primary}`in review` `` | {bdg-primary}`in review` |
| `` {bdg-success}`approved` `` | {bdg-success}`approved` |
| `` {bdg-danger-line}`outdated` `` | {bdg-danger-line}`outdated` |
| `` {octicon}`rocket` `` | {octicon}`rocket` |

Colors are `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `light`, `muted`, and
`dark`. A button links to a label or a web address:

````markdown
```{button-ref} sec_hermesbaby_usage
:color: primary

Get started
```

```{button-link} https://pypi.org/project/hermesbaby/
Hermesbaby on PyPI
```
````

See the [Sphinx Design documentation](https://sphinx-design.readthedocs.io) for all options.

## Diagrams

(sec_graphviz)=
### Graphviz

````markdown
(fig_publishing_flow)=
```{graphviz}
:caption: From author to reader
:align: center

digraph {
    rankdir=LR;
    Author -> Repository -> Site -> Reader;
}
```
````

Result:

(fig_publishing_flow)=
```{graphviz}
:caption: From author to reader
:align: center

digraph {
    rankdir=LR;
    Author -> Repository -> Site -> Reader;
}
```

## Math

Write formulas in LaTeX syntax. Text between single dollar signs stays in the line; text between
double dollar signs gets its own line. The label in parentheses is optional:

```markdown
The area is $A = \pi r^2$.

$$
E = m c^2
$$ (eq_energy)

See equation {eq}`eq_energy`.
```

Result:

The area is $A = \pi r^2$.

$$
E = m c^2
$$ (eq_energy)

See equation {eq}`eq_energy`.

(sec_data_tables)=
## Tables from data

### CSV Files

````markdown
```{csv-table} Measurements
:file: _tables/measurements.csv
:header-rows: 1
```
````

### Excel Files

Wrap the directive `xlsx-table` in `{eval-rst}`:

````markdown
```{eval-rst}
.. xlsx-table:: Measurements
   :file: _tables/measurements.xlsx
   :header-rows: 1
```
````

### Sortable and Searchable Tables

Add the class `sphinx-datatable` to a table. Readers can then sort, search, and page through it:

````markdown
```{list-table}
:header-rows: 1
:class: sphinx-datatable

* - Module
  - Lines
* - parser
  - 1200
* - writer
  - 800
```
````

(sec_data_templates)=
### Content from Data Files

`{datatemplate:yaml}` fills a [Jinja](https://jinja.palletsprojects.com/templates) template with the
content of a data file. Variants exist for `json`, `csv`, and `xml`.

````markdown
```{datatemplate:yaml} _tables/team.yaml
:template: team.tmpl
```
````

Put the template into a folder named `datatemplates`, anywhere in the source directory. The data is
available as `data`:

```jinja
{% for member in data.members %}
* {{ member.name }}: {{ member.role }}
{% endfor %}
```

## Reused content

(sec_variables)=
### Variables

Write `{{ name }}` to insert a variable. Define project-wide variables in
`docs/substitutions.yaml`:

```yaml
product: Example Product
release: "2.4"
```

Variables for one page go into its front matter. They win over the project-wide ones:

```yaml
---
myst:
  substitutions:
    release: "2.5-beta"
---
```

Every setting in `.hermesbaby` is available too, for example `{{ CONFIG_DOC__TITLE }}`. This
document has the title "{{ CONFIG_DOC__TITLE }}". Jinja filters work as well:
`{{ product | upper }}`.

### Shared Text

Insert another Markdown file into a page:

````markdown
```{include} _listings/disclaimer.md
```
````

Keep the shared file in `_listings/`, so that it does not count as a page of its own.

(sec_output_specific)=
### Content for One Output Format

````markdown
```{only} html
This sentence appears in the HTML output only.
```

```{only} latex
This sentence appears in the PDF output only.
```
````

`{toctree-only}` does the same for navigation entries. Write the condition in front of the page:

````markdown
```{toctree-only}
:maxdepth: 1

introduction
builder_html : downloads
builder_latex : signatures
```
````

(sec_overview_pages)=
## Overview pages

These directives collect content from the whole document:

| Directive | Shows |
| :-------- | :---- |
| `{list-of-figures}` | All figures, with links |
| `{list-of-tables}` | All tables, with links |
| `{todolist}` | All open todos |
| `{bibliography}` | All cited works |

````markdown
```{list-of-figures}
:caption: Figures in this document
:include-uncaptioned: false
```
````

The two lists accept these options:

| Option | Effect |
| :----- | :----- |
| `:caption:` | Heading above the list |
| `:include-uncaptioned:` | `false` leaves out figures or tables without a caption |
| `:uncaptioned-label:` | Text shown for entries without a caption |
| `:empty-message:` | Text shown when there are no entries |

The PDF always contains a list of figures and a list of tables after the table of contents.

(sec_executable_code)=
## Executable code

### Single Examples

`{jupyter-execute}` runs Python code during the build and shows the code with its result:

````markdown
```{jupyter-execute}
print(6 * 7)
```
````

### Notebooks and Executable Pages

Add a Jupyter notebook (`.ipynb`) to a `{toctree}` like any other page. A Markdown page becomes
executable with this front matter:

````markdown
---
jupytext:
  text_representation:
    format_name: myst
kernelspec:
  name: python3
  display_name: Python 3
---

# Evaluation

```{code-cell} python
:tags: [remove-input]

print("Only this result is visible")
```
````

| Tag | Effect |
| :-- | :----- |
| `hide-input` | The code is collapsed |
| `remove-input` | The code is not shown |
| `remove-output` | The result is not shown |

Add the packages your code imports to `docs/requirements.txt`. A cell may run for 60 seconds.

(sec_traceability)=
## Traceability

The extension [mlx.traceability](https://melexis.github.io/sphinx-traceability-extension) links
requirements, tests, and other items:

````markdown
```{item} REQ-EXPORT Export a report

The user can export a report as PDF.
```

```{item-list} All requirements
:filter: REQ-
```
````

`{item-matrix}`, `{item-tree}`, and `{item-piechart}` show relations between items. Hermesbaby
defines no relations for your project yet, so these are of limited use without further
configuration. For requirements with relations, consider {ref}`Sphinx Needs <sec_sphinx_needs>`.

(sec_more_syntax)=
## More syntax

| Purpose | Syntax |
| :------ | :----- |
| Menu path | `` {menuselection}`File --> Save` `` |
| Button or label in a user interface | `` {guilabel}`OK` `` |
| Command with a variable part | `` {samp}`hb html -l {language}` `` |
| CSS class for a few words | `[text]{.my-class}` |
| Image with a size, without caption | `<img src="_figures/logo.png" width="50px" alt="Logo">` |
| Sources in a list on the same page | `` {footcite}`key` `` with a `{footbibliography}` directive |
| Page description for search engines | front matter `myst`, `html_meta`, `description` |

(sec_known_limitations)=
## Features that do not work in Markdown

These features are part of Hermesbaby or of its extensions, but fail or give a wrong result in
Markdown pages:

| Feature | Problem | Use instead |
| :--- | :--- | :--- |
| `~~strikethrough~~` | Appears correctly, but its warning fails the build | Remove the text or explain the change in words |
| `[text](#heading-text)` | The target is not found | A label and `{ref}`, see {ref}`ref_cross_references` |
| `{xlsx-table}` | Shows raw text, or stops the build | `xlsx-table` in `{eval-rst}`, see {ref}`sec_data_tables` |
| `{confval}` | Shows stray LaTeX commands | `confval` in `{eval-rst}` |
| `{mdinclude}` | Fails the build | `{include}` |
| `{tags}` | Fails the build, because tag pages are switched off | Badges, such as `{bdg-info}` |
| `\|conf_metadata\|`, `\|conf_git_branch\|`, `\|conf_confidential_level\|` | Not replaced | Variables for settings, see {ref}`sec_variables`. The three names work in `.rst` pages. |
