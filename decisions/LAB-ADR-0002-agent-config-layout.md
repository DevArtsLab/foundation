# LAB-ADR-0002: Agent Configuration Layout (`.agents/`, root pointer, repo-local skills)

- Status: Proposed (decision on repo-local skills pending review)
- Date: 2026-11-20
- Amended: 2026-12-02 (hierarchical config inheritance; override-only project
  config files; verification entrypoint policy; project-only agent instructions)
- Supersedes/Amends: platform doctrine 15.5 (skills resolve from user-global
  directory; not vendored into repositories) in one specific area.

## Context

Lab repos already carry inconsistent agent configuration:

- 21 of 66 repos have a root `AGENTS.md`; 13 have `.agents/`; the relationship
  between them is undocumented.
- A private personal repo's `.agents/skills/` vendors a project skill,
  contradicting doctrine 15.5. `test-cinema` and `doc-view` carry a scaffold
  shape
  (`.agents/config.json` + `skills/.gitkeep`) with no governing rule.
- `tool-universal-ai-config` now resolves layered skill roots (source,
  installed, project, remote) and defaults to _not_ copying source-owned
  skills into project directories, pending this decision.
- `lab-check` has a `layout` section that audits the conventions below.

## Decided

1. Root `AGENTS.md` is a one-line pointer (`Read .agents/AGENTS.md`) for repos
   that adopt `.agents/`. Repos that have not adopted `.agents/` keep a full
   root `AGENTS.md`; the blueprint emits the pointer form.
2. `.agents/AGENTS.md` is the ordered entry point: project map,
   project-specific conventions, ordered actions, and the verification
   entrypoint. Executable repos provide `make check` as that entrypoint;
   Makefiles delegate to native tooling rather than duplicating command logic
   in documentation. Docs-only repos do not fabricate empty checks.
3. `.agents/config.json` is optional and holds only project-scope overrides
   for permissions and `read_config_from` flags. Workspace-level `.agents/`
   config applies to nested repositories through hierarchical resolution;
   empty scaffold configs are not emitted.
4. `.devin/hooks.v1.json` + `.devin/hooks/` carry deterministic guards
   (PreToolUse git-guard, session checks). Hooks must be non-interactive and
   fast (<5s timeout).

## Undecided: repo-local skills

Option A - global-only (current doctrine): all skills resolve from
`$AGENT_CONFIG_HOME/skills/` and the lab source repo; `.agents/skills/` is
never used. Removes the private-repo deviation by moving that skill to the lab
source repo. Simplest mental model; project-specific skills pollute the global
namespace.

Option B - permitted project-local (resolver default): `.agents/skills/` may
hold skills that only make sense inside one repo (e.g. a private personal
repo's knowledge bank). Source-owned skills are never copied in; project-local skills are
declared in `.agents/config.json` `skills.project` and audited by lab-check.
Matches what repos already do; adds a second place to look and a drift surface
lab-check must cover.

## Consequences

- `project-blueprint` template ships: root `AGENTS.md` pointer,
  `.agents/AGENTS.md`, `.agents/skills/.gitkeep`, `.devin/hooks.v1.json`,
  `.devin/hooks/git-guard.sh`. `.agents/config.json` is added only for real
  project overrides.
- `lab-check layout` warns when `.agents/` exists but `AGENTS.md` does not
  reference it, and on malformed `CHANGELOG.md` top entries.
- When the skills question is decided, update this ADR status, doctrine 15.5
  wording, `repo-layout.md`, and `tool-universal-ai-config` resolver defaults
  accordingly.
