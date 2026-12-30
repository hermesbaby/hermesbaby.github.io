(sec_hermesbaby_usage)=
# Using Hermesbaby

Hermesbaby builds and previews a documentation project from its source files. This page walks
through the everyday workflow. The command `hb` is short for `hermesbaby`; both work.

## Install Hermesbaby

Install Hermesbaby with `uv`, which keeps it separate from your other Python packages:

```bash
uv tool install hermesbaby
```

Then check which external tools are missing:

```bash
hb tools check
```

| Tool | Needed for |
| :--- | :--------- |
| Java | PlantUML diagrams |
| draw.io | Every DrawIO diagram, including exported `.drawio.svg` and `.drawio.png` files |
| Graphviz | `{graphviz}` diagrams and some PlantUML diagram types (not covered by the check) |
| LaTeX with `latexmk` and `lualatex` | PDF output (not covered by the check) |
| Visual Studio Code | Optional editor |

On Windows, `hb tools check --install` installs missing tools through [Scoop](https://scoop.sh/)
where a package is known.

## Create a project

Create a new project in the folder `my-docs`:

```bash
hb new my-docs
cd my-docs
```

Without `--template`, Hermesbaby uses the template `zero`. Choose another one with `-t`:

```bash
hb new -t arc42-en my-docs
```

| Template | Content |
| :------- | :------ |
| `zero` | A single empty page |
| `hello` | A small example with figures and a subchapter |
| `arc42-en`, `arc42-de` | An architecture document following arc42, in English or German |
| `log-ledger` | A daily log, with scripts that create and save each day's entry |

`hb new --list-templates` prints this list for your installed version.

## Configure the project

Set the title, author, language, and other settings in a menu:

```bash
hb configure
```

Hermesbaby stores the settings in the file `.hermesbaby` in the project root. Commit this file, so
that every build uses the same settings. See [Project Configuration](configuration.md) for what
you can set.

## Build and preview

Run all commands from the project root.

| Command | Result |
| :------ | :----- |
| `hb html` | HTML pages |
| `hb html-live` | HTML preview that reloads when you save a file |
| `hb pdf` | PDF document |
| `hb pdf-live` | PDF preview that reloads when you save a file |
| `hb text` | Plain text files |
| `hb clean` | Removes the build directory |

The output goes to `out/docs/<command>` by default, for example `out/docs/html/index.html`.

```{important}
`hb html`, `hb pdf`, and `hb text` treat every warning as an error. The build still runs to the end
and lists all warnings, but the command exits with an error code. Fix the warnings rather than
ignoring them: a CI job fails on them too.
```

## Build part of a project

Use `--partly` to build one section while you work on it. For a directory, Hermesbaby starts at its
`index.md` or `index.rst`. You can also pass a single Markdown or reStructuredText file:

```bash
hb html --partly docs/architecture
hb html --partly docs/architecture/system-overview.md
```

The path can be relative or absolute. When you pass a file, its containing directory becomes the
source directory. The option works for every build and preview command.

References to pages outside the part cannot be resolved. They do not break a partial build:
Hermesbaby lists them in an added chapter "Outgoing References".

## Write in Visual Studio Code

Hermesbaby ships with a set of extensions for Markdown, DrawIO, PlantUML, and Git. Install them
without access to the marketplace:

```bash
hb vscode check
hb vscode install
```

New projects also contain tasks for the common commands, such as `html-live` and
`html-live-partly`. With the bundled Tasks extension they appear in the status bar.
`hb vscode uninstall` removes the extensions again.

## Publish

`hb publish` copies the content of the `html` build folder to a web server through SSH. It uses the
settings in the menus "SCM" and "Publish" and the key `.ci/.ssh/id_rsa`. The address is built from
those settings and the current Git branch:

```text
https://<host>/<projects|users>/<owner>/<repository>/<branch>
```

```{warning}
Keep the private key out of version control.
```

On an Apache server, the published site denies access to everyone until you provide access rules.
See {ref}`sec_access_control`.

## Build in CI

On a Debian or Ubuntu build agent, install the external tools and check the documentation with:

```bash
hb ci install-tools
hb html
```

`hb ci run` goes further. It finds every folder with a `.hermesbaby` file, builds all configured
languages, packs the result, and uploads it to a [Hermes](https://github.com/hermesbaby/hermes)
documentation server. The server address and token come from `HERMES_…` environment variables.

## Next steps

Write your first page with [MyST Markdown Basics](basics.md). For translated documentation, see
[Internationalization](i18n.md).
