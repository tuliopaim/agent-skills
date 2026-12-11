# Skills

This repo is the `skills` submodule of dotfiles, at `~/dotfiles/skills`. It has a
single `main` branch for every machine: edit a skill, commit and push here, then
run `git -C ~/dotfiles/skills pull` on the other machines. No cherry-picking
between dotfiles branches.

Keep all skill sources here:

- `upstream/.agents/skills/`: third-party skills managed by the Vercel skills CLI.
- `upstream/skills-lock.json`: the CLI's source and content-hash records.
- `upstream/LICENSE-mattpocock-skills`: the MIT license for the skills from `mattpocock/skills`.
- `local/`: skills you maintain or deliberately fork.
- `pi/`: Pi-only skills linked to `~/.pi/agent/skills/`. A work machine's `~/.work-config/install.sh` also links them into `~/.pi-work/agent/skills/`.
- `pstack/`: Lauren Tan's pstack skills, not linked. To try them, replace
  `skills/upstream/.agents/skills` with `skills/pstack` in `commonDirs` in
  `nix/home/skills.nix` and rebuild. Its `bro` and `unslop` were removed because
  they clash with `local/`.
- App-specific skills live in their app's repository. A host file links them with `dotfiles.externalSkills`.
- Work skills live in each job's private work repository at `~/.work-config`.

## Add and update

Run the CLI from `upstream`. It installs relative to the current directory.
`--agent codex` selects its standard `.agents/skills/` destination; it does not
limit which agents can use the skills. Do not use `--global`.

```sh
cd ~/dotfiles/skills/upstream
npx skills@latest add mattpocock/skills --agent codex
npx skills@latest list
npx skills@latest update --project
```

`update` has no folder flag. To update from any directory without changing your
shell's working directory, run:

```sh
(cd ~/dotfiles/skills/upstream && npx skills@latest update --project)
```

`--project` updates skills tracked in `upstream/skills-lock.json`, not global
skills. Add `--yes` to skip prompts.

Review changes with `git -C ~/dotfiles/skills diff` and `git -C ~/dotfiles/skills status --short`. Upstream skills are not automatically updated at startup.
Do not edit them directly. Copy a skill into `local/` to maintain your own
version. Use a distinct folder and frontmatter name if keeping both versions.

## Agent links

Nix links individual skill folders into `~/.agents/skills/` and the Claude
profiles. Codex, Pi, and OpenCode discover the shared directory natively, and
Antigravity loads it via `~/.gemini/config/skills.json` (which excludes
Antigravity-colliding or promoted skills). Pi-only skills under `skills/pi/`
link only into `~/.pi/agent/skills/`. Duplicate folder names fail configuration
instead of silently overriding files.

Work skills are not here. A work machine's `~/.work-config/install.sh` links them
into the same folders, and dotfiles leaves those links alone.

For non-Nix machines, `symlinks.sh` creates the same per-skill links.
Nix-owned and independently installed skills are left alone.

Existing linked files reflect edits immediately. New or removed skill folders
require applying the Nix configuration. Use a `path:` flake so Nix reads the
submodule's working tree:

```sh
sudo darwin-rebuild switch --flake "path:$HOME/dotfiles?dir=nix#macbook"
```

Replace `macbook` with the host name where needed. Keep per-skill links rather
than linking a whole Claude skills directory, because Claude writes its own
`synced` skills there.

## Exceptions

Pi package skills, including Ponytail, remain package-managed. Independent home
installs such as Plannotator, agent-browser, and find-skills are unchanged.
The migration preserved all existing skill contents. The customized `unslop`
skill is now a local fork of `cursor/plugins`, removed from the upstream lock
file so CLI updates cannot overwrite it.
