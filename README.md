<p align="center"><img src="docs/assets/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/core-axiom.svg">
    <img src="docs/assets/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

# .github

> a mechub project — default community health files for fastrevmd-lab

Default community health files for [`fastrevmd-lab`](https://github.com/fastrevmd-lab).
GitHub applies the files here to any public repository under this account that
does not provide its own:

- [`SECURITY.md`](SECURITY.md) — how to report a vulnerability (GitHub Private
  Vulnerability Reporting)
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — contribution guidelines
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — expected conduct

A repository can override any of these by committing its own copy.

## Templates (not inherited)

Some configuration files must live in each repository and cannot be inherited:

- [`dependabot/`](dependabot/) — Dependabot version update configuration template.
  Copy `dependabot/dependabot.yml` to your repo's `.github/dependabot.yml`.

See each template directory's README for usage instructions.
