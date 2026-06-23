<div align="center">

<h1>📖</h1>

# OpenDoc

### Self-documenting projects. In one click.

OpenDoc is a GitHub app that reads your code and keeps your documentation
written, accurate, and up to date, automatically, on every push.

<br />

<a href="https://github.com/apps/opendoc/installations/new">
  <img src="https://img.shields.io/badge/Install%20on%20GitHub-1%20Click-2da44e?style=for-the-badge&logo=github&logoColor=white" alt="Install on GitHub" height="44" />
</a>

<br />
<br />

[![CI](https://img.shields.io/badge/build-passing-2da44e?style=flat-square)](https://github.com/opendoc/opendoc/actions)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/badge/stars-2.6k-yellow?style=flat-square&logo=github)](https://github.com/opendoc/opendoc/stargazers)
[![Docs](https://img.shields.io/badge/docs-opendoc.dev-blueviolet?style=flat-square)](https://opendoc.dev)

<sub>Documented by <a href="https://opendoc.dev">OpenDoc</a> 🤖</sub>

</div>

---

## ⚡️ One-click install

No config files. No CI setup. No YAML to copy-paste.

1. Click **[Install on GitHub](https://github.com/apps/opendoc/installations/new)**
2. Pick the repositories you want documented
3. That's it. OpenDoc opens its first pull request within minutes.

<div align="center">

```diff
  OpenDoc bot opened a pull request · 2 minutes ago
+ docs: sync README and API reference with latest changes
@@ Updated 4 files, +212 −18 @@
+ ## Authentication
+ All requests require a Bearer token in the Authorization header.
+ ### POST /v1/sessions
+ Creates a new session and returns a signed JWT.
  ✅ Ready to merge
```

</div>

---

## What you get

| | |
|---|---|
| 📝 **Always-current docs** | Every merge updates the docs. No more `README` that lies. |
| 🔍 **Reads your actual code** | Understands structure, APIs, and intent, not just docstrings. |
| 🔀 **Ships as pull requests** | You review and merge. OpenDoc never pushes to `main` behind your back. |
| 🎯 **Zero config** | Works the moment you install it. Customize later if you want. |
| 🌐 **Any language** | Python, TypeScript, Go, Rust, Java, and more out of the box. |
| 🔒 **Private by default** | Your code never leaves your repo's permission scope. |

---

## How it works

```
  ┌────────────┐      ┌──────────────┐      ┌─────────────────┐
  │  You push  │ ───▶ │   OpenDoc    │ ───▶ │  Pull request   │
  │   code     │      │  reads diff  │      │  with fresh docs│
  └────────────┘      └──────────────┘      └─────────────────┘
                                                     │
                                            you review & merge ✅
```

OpenDoc listens for pushes, understands what changed, and opens a clean,
reviewable PR that brings your `README`, API reference, and guides back in
sync. You stay in control. It just does the writing.

---

## Quickstart

```bash
# Prefer the CLI? Run OpenDoc locally before installing the app.
npx opendoc init
```

```yaml
# Or drop it into any workflow as a GitHub Action:
# .github/workflows/docs.yml
name: OpenDoc
on: [push]
jobs:
  document:
    runs-on: ubuntu-latest
    steps:
      - uses: opendoc/action@v1
```

---

## Configuration (optional)

OpenDoc works with zero config. When you want to tune it, drop an
`opendoc.yml` in your repo root:

```yaml
# opendoc.yml
docs_dir: docs/          # where generated docs live
include:                 # only document what you want
  - src/**
  - packages/**
exclude:
  - "**/*.test.ts"
voice: concise           # concise | detailed | friendly
open_prs: true           # set false to commit directly
```

---

## Loved by developers

> "Installed it on a Friday, woke up Monday to a fully documented repo. Genuinely felt like magic." — *Staff Engineer, YC startup*

> "We deleted our 'update the docs' Jira column. OpenDoc just handles it." — *Eng Lead*

> "The only documentation tool my team didn't quietly stop using after a week." — *OSS maintainer*

---

## FAQ

<details>
<summary><b>Does it push to my main branch?</b></summary>
<br />
Never. OpenDoc opens pull requests. You review and merge on your terms.
You can opt into direct commits with <code>open_prs: false</code>.
</details>

<details>
<summary><b>What does it cost?</b></summary>
<br />
Free forever for individuals and public repositories. Paid plans add private
repos, team dashboards, and custom brand voice.
</details>

<details>
<summary><b>Is my code safe?</b></summary>
<br />
OpenDoc operates entirely within the permissions you grant at install and
never stores your source. It's open source (AGPL-3.0), so you can read
exactly what it does.
</details>

<details>
<summary><b>Which languages are supported?</b></summary>
<br />
Python, TypeScript/JavaScript, Go, Rust, Java, Ruby, C#, and more. New
languages are added every release.
</details>

---

<div align="center">

## Ready to take a holiday from documentation?

<a href="https://github.com/apps/opendoc/installations/new">
  <img src="https://img.shields.io/badge/Install%20on%20GitHub-1%20Click-2da44e?style=for-the-badge&logo=github&logoColor=white" alt="Install on GitHub" height="44" />
</a>

<br />
<br />

<sub>Open source under AGPL-3.0 · Built by developers who hate writing docs</sub>

<br />
<sub>⭐️ Star us if OpenDoc saved you an afternoon</sub>

</div>
