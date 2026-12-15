# notes

Personal knowledge base: guides, reference lists, and documentation, mostly endpoint engineering (Intune, Autopilot, ConfigMgr, Jamf, PowerShell) and homelab.

## Index

### Guides
- [SSH keys in PowerShell 7](docs/guides/ssh-keys-pwsh.md): create, import, agent, servers, config, troubleshooting
- [WSL2 with Debian](docs/guides/wsl2-debian-setup.md): install, systemd, filesystem layout, infra tooling
- [Infra toolchain on Debian / WSL](docs/guides/infra-toolchain.md): what OpenTofu, Ansible, SOPS, age, pre-commit and the linters are for; install, check, update
- [Getting started with config as code](docs/guides/config-as-code-intro.md): tutorial on OpenTofu + Ansible concepts, syntax, secrets and hands-on exercises
- [Bitwarden SSH agent in WSL](docs/guides/bitwarden-ssh-agent-wsl.md): vault-held SSH keys from Windows and WSL via `npiperelay` + `socat`
- [Multiple GitHub accounts over SSH](docs/guides/git-multiple-github-accounts-ssh.md): per-account auth and commit signing, picked by folder

### Reference
- [RSS feeds](docs/reference/rss-feeds.md): master feed list for NetNewsWire

## Layout

```
docs/
├── guides/      step-by-step how-tos
└── reference/   lists and lookups
```

**Conventions**
- Markdown only, lowercase-hyphenated file names (`like-this.md`)
- Organize by type first (guides vs. reference); add topic subfolders only once a folder gets crowded
- Add every new page to the index above
- Nothing employer- or client-specific: genericize names, tenants, domains, and credentials before committing

## Future state: Zensical site

**Goal:** publish this repo as a searchable, browsable docs site on GitHub Pages, while the Markdown files stay the single source of truth and keep reading fine directly on GitHub.

**Why a static site generator:** the notes are already plain Markdown in a `docs/` tree. A generator adds search, navigation, and a clean reading experience (including on a phone) with no changes to how pages are written and no server to run.

**Why [Zensical](https://zensical.org/) rather than MkDocs Material:** this plan originally named MkDocs Material, but Material is now in maintenance mode (security and critical fixes only, through November 2026). Zensical is its successor from the same team. It reads `mkdocs.yml` natively, is faster on rebuilds, and is where new development is happening. Starting on it avoids a migration later.

**Caveat:** Zensical is young (0.0.x releases) and not yet at full feature parity with MkDocs plugins. That is fine for plain Markdown notes; pin the version in CI so builds stay reproducible.

**Steps** (additive, nothing existing moves):

1. Run `zensical new` (or hand-write the config) to add the project config at the repo root with `site_name` and `nav`
2. Optionally add `docs/index.md` as the site home page (this README's index can move there)
3. Add `.github/workflows/docs.yml` that runs `zensical build --clean` and deploys `site/` with the official Pages actions (see the [publishing docs](https://zensical.org/docs/publish-your-site/))
4. In the repo settings, set Pages source to **GitHub Actions**

Until then, everything reads fine directly on GitHub.

### Possible later: a blog

If a blog is ever wanted, keep it separate from these docs and build it with [Hugo](https://gohugo.io/) in its own repo, with its own Pages site. Zensical is built for documentation (nav tree, search), while Hugo is built for chronological content (posts, tags, RSS, archives) and ships as a single binary with no Python needed. Same Markdown, different tool for a different job. [Astro](https://astro.build/) is the main alternative if a more custom design is wanted.
