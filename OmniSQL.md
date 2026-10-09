# 🎉 OmniSQL: The Next-Generation SQL Linter

[![npm version](https://badge.fury.io/js/omnisql.svg)](https://www.npmjs.com/package/omnisql)
[![PyPI version](https://badge.fury.io/py/omnisql.svg)](https://pypi.org/project/omnisql/)
[![VS Marketplace](https://vsmarketplacebadge.apphb.com/version/omnisql.omnisql-vscode.svg)](https://marketplace.visualstudio.com/items?itemName=omnisql.omnisql-vscode)

We are incredibly excited to announce the official launch of **OmniSQL**!

After extensive development and stabilization, OmniSQL is ready to completely change how data engineers, analysts, and developers write SQL. Built natively in **Rust**, OmniSQL is not just a style checker—it is a blazingly fast, context-aware semantic engine that actually understands your database schemas, catches security risks, and estimates query costs before they ever reach production.

---

## 📑 Table of Contents

- [🚀 Key Highlights](#-key-highlights)
  - [⚡ Blazing-Fast Rust Core](#-blazing-fast-rust-core)
  - [🧠 Semantic & Schema Awareness](#-semantic--schema-awareness)
  - [💸 Cost & Security Analysis](#-cost--security-analysis)
  - [🔌 WebAssembly (WASM) Plugin Ecosystem](#-webassembly-wasm-plugin-ecosystem)
  - [🛠️ Flawless Developer Experience](#️-flawless-developer-experience)
- [📦 Installation](#-installation)
  - [Via npm (JavaScript / TypeScript Ecosystems)](#via-npm-javascript--typescript-ecosystems)
  - [Via PyPI (Python / dbt Ecosystems)](#via-pypi-python--dbt-ecosystems)
  - [Via VS Code Extension](#via-vs-code-extension)
- [📖 Usage Guide](#-usage-guide)
  - [Linting Commands](#linting-commands)
  - [CLI Flags & Options Reference](#cli-flags--options-reference)
  - [Auto-Fix Capabilities & Limitations](#auto-fix-capabilities--limitations)
- [🔄 Upgrading OmniSQL](#-upgrading-omnisql)

---

## 🚀 Key Highlights

### ⚡ Blazing-Fast Rust Core
Forget waiting minutes for your linter to run across your dbt project. OmniSQL's lexer and parser are written entirely in Rust, analyzing thousands of files in milliseconds.

### 🧠 Semantic & Schema Awareness
Unlike legacy linters that only inspect syntax, OmniSQL natively ingests your DDL files or dbt `manifest.json`:
- **Invalid Column Detection**: Catches typos and missing columns by verifying queries against your actual table schemas.
- **Ambiguity Checks**: Ensures columns are properly qualified when performing complex `JOIN` operations across tables.

### 💸 Cost & Security Analysis
In cloud data warehouses, a bad query is expensive:
- **Cost Rules**: OmniSQL statically analyzes `WHERE` clauses and `JOIN` conditions, warning you about accidental Cartesian (`1=1`) cross-joins and enforcing filters on partitioned tables.
- **Security Rules**: Automatically flags the selection of unmasked `@PII` columns, prevents overly permissive `GRANT ALL` statements, and catches dangerous `DROP TABLE` migrations.

### 🔌 WebAssembly (WASM) Plugin Ecosystem
Need to enforce a company-specific naming convention or business rule? You don't need to learn Rust. Write your custom rules in TypeScript, Python, or Go, compile them to WebAssembly, and run them securely and natively within OmniSQL's core.

### 🛠️ Flawless Developer Experience
We believe tooling should fade into the background. OmniSQL ships with:
- **VS Code Extension (`omnisql-vscode`)**: A native Language Server Protocol (LSP) implementation that provides real-time squiggles and diagnostics as you type.
- **Auto-Fixer**: Run `omnisql lint --fix` to instantly resolve style violations (casing, commas, whitespace) across your entire project.

---

## 📦 Installation

OmniSQL distributes native binaries seamlessly. You don't need a Rust toolchain to install it—we've built pure, JIT-downloading wrappers for your favorite ecosystems.

### Via npm (JavaScript / TypeScript Ecosystems)

```bash
npm install -g omnisql
```

### Via PyPI (Python / dbt Ecosystems)

```bash
pip install omnisql
```

### Via VS Code Extension

Search for **OmniSQL** in the Extensions Marketplace and click **Install**, or run:
```bash
code --install-extension omnisql.omnisql-vscode
```
> 📦 [OmniSQL on Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=omnisql.omnisql-vscode)

---

## 📖 Usage Guide

### Linting Commands
You can run OmniSQL from the command line to lint your SQL files:

- **Lint a single file:**
  ```bash
  omnisql lint path/to/query.sql
  ```

- **Lint an entire directory:**
  ```bash
  omnisql lint ./sql_queries/
  ```

- **Auto-fix violations:**
  ```bash
  omnisql lint --fix ./sql_queries/
  ```

- **Lint with a specific configuration file:**
  ```bash
  omnisql lint --config path/to/omnisql.yaml ./sql_queries/
  ```

- **Lint with a DDL schema (for semantic validation):**
  ```bash
  omnisql lint --schema path/to/schema.sql ./sql_queries/
  ```
  *To apply style fixes while validating against a schema, add the `--fix` flag:*
  ```bash
  omnisql lint --fix --schema path/to/schema.sql ./sql_queries/
  ```

- **Lint with a dbt manifest (for native dbt project validation):**
  ```bash
  omnisql lint --dbt-manifest target/manifest.json ./sql_queries/
  ```
  *To apply style fixes while validating against a manifest, add the `--fix` flag:*
  ```bash
  omnisql lint --fix --dbt-manifest target/manifest.json ./sql_queries/
  ```

- **Lint with a specific SQL dialect (e.g., Snowflake):**
  OmniSQL defaults to PostgreSQL. If you are parsing Snowflake-specific syntax (like `VARIANT` JSON paths or `QUALIFY` clauses), switch the dialect:
  ```bash
  omnisql lint --dialect snowflake ./sql_queries/
  ```

### CLI Flags & Options Reference

| Option | Description | Example |
| :--- | :--- | :--- |
| `--fix` | Automatically fixes stylistic violations (casing, commas, whitespace) | `omnisql lint --fix ./sql_queries/` |
| `--config <path>` | Path to a custom YAML configuration file | `omnisql lint --config omnisql.yaml ./sql_queries/` |
| `--schema <path>` | Ingests a DDL schema file for semantic validation | `omnisql lint --schema schema.sql ./sql_queries/` |
| `--dbt-manifest <path>` | Ingests dbt `manifest.json` for model & column resolution | `omnisql lint --dbt-manifest target/manifest.json ./sql_queries/` |
| `--dialect <dialect>` | Specifies the target SQL dialect (e.g., `postgres`, `snowflake`) | `omnisql lint --dialect snowflake ./sql_queries/` |

### Auto-Fix Capabilities & Limitations

> [!WARNING]
> **Disclaimer regarding Auto-Fix (`--fix`)**:
> OmniSQL's auto-fix engine currently only resolves **stylistic violations** (such as SQL keyword casing and trailing commas). It will *not* automatically repair semantic, cost, or security errors (e.g., it will not auto-generate missing `JOIN` conditions or automatically mask `@PII` columns).

---

## 🔄 Upgrading OmniSQL

To stay up to date with the latest features, performance improvements, and rule additions, upgrade OmniSQL using your package manager:

- **Via npm:**
  ```bash
  npm update -g omnisql
  ```

- **Via PyPI:**
  ```bash
  pip install --upgrade omnisql
  ```