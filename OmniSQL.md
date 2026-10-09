# OmniSQL

OmniSQL is a command-line SQL linter written in Rust. It checks SQL files for style problems and, when given a schema, for semantic problems such as unknown or ambiguous columns. It also includes rules for risky query patterns (cost) and risky statements (security), supports custom rules written as WebAssembly (WASM) modules, and provides editor diagnostics through a language server.

| | |
|---|---|
| **Current version** | 1.1.0 |
| **License** | MIT |
| **Default SQL dialect** | PostgreSQL |
| **Source code** | [github.com/Shivam-Jha96/omnisql](https://github.com/Shivam-Jha96/omnisql) |
| **Release notes** | [`release_notes/`](https://github.com/Shivam-Jha96/omnisql/tree/main/release_notes) |

---

## What OmniSQL checks

| Category | Check | Needs schema? | Auto-fixable with `--fix`? |
|---|---|---|---|
| Style | Keyword casing, trailing commas, whitespace | No | Yes |
| Semantic | Invalid (unknown) column references | Yes | No |
| Semantic | Ambiguous, unqualified columns in `JOIN`s | Yes | No |
| Cost | Cartesian joins, such as a `1=1` join condition | No | No |
| Cost | Missing filter on a partitioned table | Yes | No |
| Security | Selecting unmasked `@PII` columns | Yes | No |
| Security | Overly permissive `GRANT ALL` statements | No | No |
| Security | `DROP TABLE` statements (for example in migrations) | No | No |

> **TODO (author):** Add the rule ID and default severity for every row above, and link each one to a rule page. Also confirm the "Needs schema?" column; it is inferred from the feature descriptions.

### What OmniSQL does not do

- **`--fix` only repairs style.** It does not repair semantic, cost, or security findings. For example, it will not generate a missing `JOIN` condition or mask a `@PII` column.
- **Cost rules are static checks on the query text.** OmniSQL does not execute queries and does not produce a monetary cost estimate.
- **Semantic checks are only as good as the schema you provide.** Without `--schema` or `--dbt-manifest`, schema-dependent rules cannot run.

---

## Installation

You do not need a Rust toolchain. The npm and PyPI packages are thin wrappers that fetch the native OmniSQL binary for your platform.

| Ecosystem | Command |
|---|---|
| npm | `npm install -g omnisql` |
| PyPI | `pip install omnisql` |
| VS Code | `code --install-extension omnisql.omnisql-vscode` |

The VS Code extension is also available on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=omnisql.omnisql-vscode).

Check that the install worked:

```bash
omnisql --help
```

> **TODO (author):** Document (1) where the wrapper downloads the binary from, (2) whether downloads are checksum-verified, (3) how to install in an offline or air-gapped environment, (4) supported OS and CPU architectures, and (5) minimum Node.js and Python versions.

### Upgrading

```bash
# npm
npm update -g omnisql

# PyPI
pip install --upgrade omnisql
```

See [`release_notes/`](https://github.com/Shivam-Jha96/omnisql/tree/main/release_notes) for what changed in each version.

---

## Quick start

Lint a single file:

```bash
omnisql lint path/to/query.sql
```

Lint a directory:

```bash
omnisql lint ./sql_queries/
```

Add schema validation by passing a DDL file:

```bash
omnisql lint --schema path/to/schema.sql ./sql_queries/
```

> **TODO (author):** Paste real output from a lint run here: a few findings showing the file, line, rule ID, severity, and message. Readers want to see what a finding looks like before they install.

---

## Command reference

```text
omnisql lint [OPTIONS] <PATH>
```

`<PATH>` is a SQL file or a directory of SQL files.

| Option | Description | Example |
|---|---|---|
| `--fix` | Automatically fixes **style** violations only (keyword casing, trailing commas, whitespace). | `omnisql lint --fix ./sql_queries/` |
| `--config <path>` | Path to a YAML configuration file. | `omnisql lint --config omnisql.yaml ./sql_queries/` |
| `--schema <path>` | A DDL file used for semantic validation. | `omnisql lint --schema schema.sql ./sql_queries/` |
| `--dbt-manifest <path>` | A dbt `manifest.json` used to resolve models and columns. | `omnisql lint --dbt-manifest target/manifest.json ./sql_queries/` |
| `--dialect <dialect>` | SQL dialect to parse. Defaults to `postgres`. | `omnisql lint --dialect snowflake ./sql_queries/` |

Options can be combined. For example, to fix style issues while also validating against a schema:

```bash
omnisql lint --fix --schema schema.sql ./sql_queries/
```

> **TODO (author):** Document (1) the full list of values accepted by `--dialect`, (2) exit codes (in particular, whether findings produce a non-zero exit), (3) available output formats (text, JSON, SARIF, etc.), (4) whether multiple paths can be passed, and (5) any other subcommands besides `lint`.

---

## Guides

### Validate queries against a schema (DDL)

Pass a DDL file with `--schema` and OmniSQL checks column references against the tables it defines.

`schema.sql`:

```sql
CREATE TABLE customers (
    id INT PRIMARY KEY,
    email TEXT,
    created_at TIMESTAMP
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    created_at TIMESTAMP,
    total NUMERIC
);
```

`query.sql`:

```sql
-- Invalid column: "emial" is not a column of customers
SELECT emial FROM customers;

-- Ambiguous columns: "id" and "created_at" exist in both tables
SELECT id, created_at
FROM customers c
JOIN orders o ON o.customer_id = c.id;
```

Run:

```bash
omnisql lint --schema schema.sql query.sql
```

The first statement should be reported as an invalid column, and the second as ambiguous column references. Qualify the columns (`c.id`, `o.created_at`) to resolve the second.

> **TODO (author):** Replace the sentence above with the actual output from this exact example.

### Validate dbt models

Generate a manifest with dbt, then point OmniSQL at it:

```bash
dbt parse
omnisql lint --dbt-manifest target/manifest.json ./models/
```

OmniSQL uses the manifest to resolve models and their columns.

> **TODO (author):** State clearly how Jinja is handled. Should users lint the raw model files in `models/` (containing `{{ ref() }}` and macros) or the compiled SQL in `target/compiled/`? This is the first question most dbt users will ask.

### Choose a SQL dialect

OmniSQL parses PostgreSQL by default. For dialect-specific syntax, such as Snowflake `VARIANT` JSON paths or `QUALIFY` clauses, set the dialect explicitly:

```bash
omnisql lint --dialect snowflake ./sql_queries/
```

### Fix style issues automatically

```bash
omnisql lint --fix ./sql_queries/
```

> [!WARNING]
> `--fix` resolves **stylistic violations only**, such as keyword casing and trailing commas. It does not repair semantic, cost, or security findings. Those must be fixed by hand.

Recommended workflow: commit your work first, run `--fix`, and review the resulting diff before committing.

### Work with `@PII` columns

OmniSQL flags queries that select unmasked columns marked `@PII`.

> **TODO (author):** Explain how a column is marked as PII (DDL comment? config file? manifest metadata?), how to declare a column as masked, and show an example finding. This feature cannot be used without it.

### Work with partitioned tables

OmniSQL can require a filter on partitioned tables.

> **TODO (author):** Explain how OmniSQL learns which tables are partitioned and on which column, and show an example of a passing and a failing query.

---

## Configuration

Use `--config` to point OmniSQL at a YAML file:

```bash
omnisql lint --config omnisql.yaml ./sql_queries/
```

> **TODO (author):** Document the configuration file. At minimum: a complete annotated example, how to enable or disable a rule, how to set rule severity, how to exclude files or directories, how to suppress a finding inline in SQL, and how to register plugins. Also state whether a config file is discovered automatically.

---

## Custom rules (WASM plugins)

OmniSQL embeds a WebAssembly runtime, so you can add organization-specific rules (naming conventions, banned functions, required filters) without modifying OmniSQL itself. Plugins are compiled to WebAssembly modules and run inside the sandboxed runtime.

> **TODO (author):** This section needs a real guide before the feature can be considered documented:
> - the plugin interface (functions the module must export, and how SQL or an AST is passed in and findings are returned);
> - a minimal, complete example plugin and the exact build command;
> - how to register the plugin with OmniSQL;
> - which source languages you have actually tested. The repository's own test plugin appears to be a Rust crate, so only list TypeScript, Python, or Go if you have working examples for them.

---

## Editor integration

### VS Code

The `omnisql-vscode` extension reports diagnostics as you type, using OmniSQL's language server (LSP).

```bash
code --install-extension omnisql.omnisql-vscode
```

> **TODO (author):** Document extension settings (schema path, dialect, config path), and how to run the language server with other editors (Neovim, JetBrains, Helix) — the exact command and any arguments.

---

## Continuous integration

Run OmniSQL on every pull request so findings block the merge. This example uses GitHub Actions:

```yaml
name: SQL lint
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install -g omnisql
      - run: omnisql lint --schema schema.sql ./sql_queries/
```

> **TODO (author):** Confirm that `omnisql lint` exits non-zero when it finds violations (the job above relies on it), and document how to control which severities fail the build. Consider also documenting a pre-commit hook and pinning a specific OmniSQL version in CI.

---

## Known limitations

- `--fix` handles style violations only.
- Cost rules are static analysis; they do not run queries or call a warehouse's cost estimator.
- Schema-dependent rules require `--schema` or `--dbt-manifest`.
- The default dialect is PostgreSQL; other dialects must be selected with `--dialect`.

> **TODO (author):** List other known gaps, for example SQL constructs that are not yet parsed, how `SELECT *`, CTEs, and subqueries are treated by the semantic checks, and any known false positives.

---

## Getting help and contributing

- **Report a bug or request a feature:** [open an issue](https://github.com/Shivam-Jha96/omnisql/issues)
- **Contribute:** see [CONTRIBUTING.md](https://github.com/Shivam-Jha96/omnisql/blob/main/CONTRIBUTING.md) for repository layout and conventions
- **License:** MIT