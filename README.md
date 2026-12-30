<div align="center">
<img src="https://cdn.nedbot.org/icons/blue.png" width="112" alt="NedBot logo">

<h1>@TeamNedBot/template</h1>
<p><strong>Shared repository configuration and GitHub template for NedBot projects.</strong></p>

<p>
    <a href="https://discord.gg/pMQh2fdCV5"><img src="https://img.shields.io/badge/Discord-Join%20server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord server"></a>
    <a href="https://github.com/TeamNedBot/template"><img src="https://img.shields.io/github/stars/TeamNedBot/template?style=for-the-badge&logo=github&label=Stars" alt="GitHub stars"></a>
    <a href="https://github.com/TeamNedBot/template/fork"><img src="https://img.shields.io/github/forks/TeamNedBot/template?style=for-the-badge&logo=github&label=Forks" alt="GitHub forks"></a>
</p>
<p>
    <a href="https://github.com/TeamNedBot/template/issues"><img src="https://img.shields.io/github/issues/TeamNedBot/template?style=flat-square&logo=github" alt="GitHub issues"></a>
    <a href="https://github.com/TeamNedBot/template/blob/master/LICENSE"><img src="https://img.shields.io/github/license/TeamNedBot/template?style=flat-square" alt="License"></a>
    <a href="https://github.com/TeamNedBot/template/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/TeamNedBot/template/ci.yml?branch=master&style=flat-square&logo=githubactions&label=CI" alt="CI status"></a>
    <a href="https://github.com/TeamNedBot/template/commits/master"><img src="https://img.shields.io/github/last-commit/TeamNedBot/template?style=flat-square&logo=git" alt="Last commit"></a>
</p>
</div>

---

## Overview

`template` provides the baseline configuration and repository conventions used across NedBot projects. Create new repositories from this template, then extend or override its defaults where the project requires additional tooling.

This repository is a template, not a runtime package or application. It intentionally contains no application source, entry point, or build output.

## Using this template

1. Create a repository using **Use this template**.
2. Update the package name, description, repository metadata and README.
3. Add the project's own source directories and dependencies.
4. Extend the ESLint and TypeScript configuration only where necessary.

Project-specific configuration should build on these defaults rather than replacing them wholesale. For example, a Next.js project can add its framework-specific ESLint rules and TypeScript options while retaining the shared conventions.

## TypeScript and modules

New projects should use TypeScript and native Node.js ESM:

- Set `"type": "module"` in `package.json`.
- Use `module: "ESNext"` and `moduleResolution: "Bundler"`.
- Use `import` and `export`, with extensionless relative imports in TypeScript source.
- Run `tsc-alias` after compilation to add `.js` extensions to emitted relative imports so the output runs as native Node.js ESM.
- Use Node.js 22.18 or newer.

Tooling configuration may use `.mjs` when it needs to be explicitly ESM. Copyable project-level configurations are provided in `templates/tsconfig.json` and `templates/tsconfig.test.json`. Move them into the new repository root as `tsconfig.json` and `tsconfig.test.json`, then remove the `templates/` directory. The production configuration emits application source from `src/`; the test configuration typechecks source and tests without emitting files. Adjust paths and options for the project as needed.

## Customisation

Keep shared defaults in `template`. Add project-specific configuration in the consuming repository, and document any intentional deviation so projects remain consistent where possible.
