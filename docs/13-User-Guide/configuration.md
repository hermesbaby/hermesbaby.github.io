(sec_project_configuration)=
# Project Configuration

A Hermesbaby project works without any configuration. This page lists the settings and optional
files you can add as the project grows.

(sec_project_settings)=
## Settings in `.hermesbaby`

`hb configure` edits the settings in a menu and stores them in `.hermesbaby`. After an update of
Hermesbaby, add new settings with their defaults without opening the menu:

```bash
hb configure --update
```

The most important settings are:

| Setting | Meaning |
| :--- | :--- |
| `CONFIG_DOC__TITLE`, `CONFIG_DOC__AUTHOR`, `CONFIG_DOC__PROJECT` | Title, author, and project name. The title also sets the name of the PDF file. |
| `CONFIG_DOC__YEAR` | First copyright year, see {ref}`sec_copyright_year`. |
| `CONFIG_DOC__LANGUAGE` | Language of the document: `en` or `de`. |
| `CONFIG_DOC__CONFIDENTIALITY_LEVEL` | Public, Internal, Confidential, or Strictly confidential. Choose it in the menu. |
| `CONFIG_I18N__LANGUAGES`, `CONFIG_I18N__DIR_LOCALES` | Translations, see [Internationalization](i18n.md). |
| `CONFIG_BUILD__DIRS__SOURCE`, `CONFIG_BUILD__DIRS__CONFIG`, `CONFIG_BUILD__DIRS__BUILD` | Folders for sources, configuration files, and output. The defaults are `docs`, `docs`, and `out/docs`. |
| `CONFIG_BUILD__PORTS__HTML__LIVE`, `CONFIG_BUILD__PORTS__PDF__LIVE` | Ports for the live previews. `0` picks a free port. |
| `CONFIG_LINK_PATTERNS__JIRA` and others | Link targets of the roles, see {ref}`sec_link_patterns`. |
| `CONFIG_STYLING__COLOR_PRIMARY`, `CONFIG_STYLING__COLOR_ACCENT` | Theme colors by name, for example `indigo` or `blue-grey`. |
| `CONFIG_STYLING__GLOBALTOC_DEPTH` | Depth of the navigation tree in the sidebar and of the contents in the PDF. |
| `CONFIG_PUBLISH__CREATE_AND_EMBED_PDF`, `CONFIG_PUBLISH__TARBALL` | Add the PDF or a `site.tar.gz` to the site. Used by `hb ci run` only. |

### Override a setting for one build

An environment variable with the name of a setting is stronger than `.hermesbaby`:

```bash
CONFIG_DOC__TITLE="Draft for review" hb html
```

(sec_copyright_year)=
### Copyright year

Hermesbaby generates the copyright notice from `CONFIG_DOC__AUTHOR` and `CONFIG_DOC__YEAR`. A year
earlier than the current build year is shown as a range that ends in the build year. The current or
a future year is shown by itself. The default `0` omits the year.

```ini
CONFIG_DOC__YEAR=1976
```

(sec_link_patterns)=
### Link patterns

The roles `{jira}`, `{issue}`, `{repo}`, `{job}`, and `{user}` turn a short text into a link. Each
role has a pattern in which `%s` stands for that text:

```ini
CONFIG_LINK_PATTERNS__JIRA="https://jira.example.com/browse/%s"
CONFIG_LINK_PATTERNS__USER="https://github.com/%s"
```

With this pattern, `` {jira}`PRJ-123` `` links to `https://jira.example.com/browse/PRJ-123`. The
defaults point to GitHub. Set `CONFIG_LINK_PATTERNS__JIRA` and `CONFIG_LINK_PATTERNS__ISSUE` to your
own tracker, because their defaults link to the issues of Hermesbaby itself.

(sec_project_files)=
## Optional project files

Hermesbaby picks up these files when they exist. Paths are relative to the source directory, usually
`docs`. `conf.py`, `requirements.txt`, and `htaccess.yaml` belong in the configuration directory,
which is the same folder by default.

| File or folder | Purpose |
| :--- | :--- |
| `bibliography.bib`, `bibliography/*.bib` | BibTeX entries, see {ref}`ref_citations` |
| `substitutions.yaml` | Project-wide variables, see {ref}`sec_variables` |
| `datatemplates/` (in any folder) | Templates for pages from data, see {ref}`sec_data_templates` |
| `cross-doc-ref.config.yaml` | Links into other documents, see {ref}`sec_other_documents` |
| `redirects.txt` | Forwards from old page addresses, see {ref}`sec_redirects` |
| `plantuml.config` | PlantUML settings that replace the built-in ones |
| `web_root/` | Files that are copied unchanged into the root of the HTML site |
| `htaccess.yaml` | Users and groups with access to the published site, see {ref}`sec_access_control` |
| `conf.py`, `requirements.txt` | Additional Sphinx extensions, see {ref}`sec_custom_extensions` |

(sec_redirects)=
### Redirects for moved pages

List the old and the new file, relative to the source directory, one pair per line:

```text
"old-page.md" "new-folder/index.md"
```

A reader who opens the old address is sent to the new page. Partial builds skip the redirects.

(sec_other_documents)=
### Links into other documents

You can refer to labels in any other document that was built with Sphinx or Hermesbaby and is
reachable through HTTP. Describe the documents in `cross-doc-ref.config.yaml`:

```yaml
specifications:
  - identifier: handbook
    url: https://docs.example.com/handbook
    options: null
```

Then put the identifier in front of the label:

```markdown
See {ref}`handbook:sec_release_process`.
```

```{attention}
Write `options: null`. Without that line, or with `options: {}`, the build stops with an
"Invalid inventory location" error.
```

(sec_access_control)=
### Access control for the published site

Every HTML build contains an `.htaccess` file for Apache that denies access to everyone. To grant
access, list users and groups in `htaccess.yaml`:

```yaml
ldap-user:
    - some-user

ldap-group:
    - some-group
```

Then generate `web_root/.htaccess` from it. The command looks up the names in Active Directory, so
run it on a Windows computer in the domain:

```bash
hb htaccess update
```

You can also write `web_root/.htaccess` by hand. `hb htaccess groups` lists the groups of one or
more people; `hb htaccess members` lists the members of a group.

(sec_custom_extensions)=
## Additional Sphinx extensions

Add Python packages to `requirements.txt` and enable them in `conf.py`. Hermesbaby installs missing
packages at the start of the next build.

`conf.py` works differently from the one in a plain Sphinx project. Hermesbaby provides four
objects, and only these have an effect:

| Object | Use |
| :----- | :-- |
| `extensions` | Append the names of extensions |
| `roles` | Register your own roles |
| `nodes` | Create the document nodes for your roles |
| `app` | Connect to Sphinx events with `app.connect(…)` |

```{attention}
Other variables are ignored. For example, `html_theme = "…"` in `conf.py` changes nothing.
```

`hb venv` creates a `.venv` folder with the same Python version and the packages from
`requirements.txt`, for example for your editor.

(sec_sphinx_needs)=
### Requirements with Sphinx Needs

Hermesbaby does not install `sphinx-needs` by default. Pin the version as shown, because newer
releases emit warnings that fail the build:

```text
# docs/requirements.txt
sphinx-needs>=5.1.0,<6.0.0
```

```python
# docs/conf.py
extensions.append("sphinx_needs")
```

Hermesbaby then provides the directives `{req}`, `{spec}`, `{decision}`, `{constraint}`,
`{concept}`, `{comp}`, `{if}`, `{con}`, `{block}`, and `{uc}`:

````markdown
```{req} Export a report
:id: REQ_EXPORT

The user can export a report as PDF.
```

See {need}`REQ_EXPORT`.

```{needtable}
:types: req
```
````

The arc42 templates enable Sphinx Needs from the start.

(sec_mermaid)=
### Mermaid diagrams

The Mermaid extension is installed but not enabled. Turn it on in `conf.py`:

```python
extensions.append("sphinxcontrib.mermaid")
```

````markdown
```{mermaid}
graph TD
  A --> B
```
````

### Your own role

This example adds a role `{param}` that shows its text in bold:

```python
# docs/conf.py
def param_role(name, rawtext, text, lineno, inliner, options={}, content=[]):
    return [nodes.strong(rawtext, text)], []


roles.register_local_role("param", param_role)
```

Use it as `` {param}`threshold` ``.
