# backspec

Spec Kit with Backlog.md inside it.

backspec is a starting point for a repository where people and coding agents work from written specs, and where every task has one home. [GitHub Spec Kit](https://github.com/github/spec-kit) gives the steps from an idea to a spec, a plan and code. [Backlog.md](https://github.com/MrLesk/Backlog.md) keeps tasks as files in the repository. Here the steps read and write the backlog, so there is no `tasks.md`, and several agents can work side by side without knowing of each other.

It is a set of files with placeholders. There is no generator and no fork of either tool.

## What comes from where

**From Spec Kit** (version 1.5.1, MIT, copyright GitHub, Inc.; the licence is in [`.specify/LICENSE`](.specify/LICENSE)):

| Files | State |
|---|---|
| `.specify/scripts/`, `.specify/templates/spec-template.md`, `constitution-template.md`, `tasks-template.md`, `.specify/.gitignore`, the `speckit-constitution` skill | Theirs, unchanged |
| `.specify/templates/plan-template.md`, `checklist-template.md` | Theirs, with single lines changed to name the backlog |
| The skills `speckit-specify`, `-clarify`, `-plan`, `-tasks`, `-analyze`, `-checklist`, `-implement`, `-converge` in `.claude/skills/` | Theirs, changed where they read or write tasks, questions, decisions and milestones |
| `.specify/templates/overrides/tasks-template.md` | Theirs, rewritten for tasks in the backlog. It takes the place of the stock one |
| `.specify/workflows/`, `.specify/integrations/`, `.specify/*.json` | Theirs, as `specify init` wrote them |

`.specify/integrations/*.manifest.json` holds the hash of each stock file, so a changed file can be told from an unchanged one.

**From Backlog.md** (MIT): nothing is copied. `tools/backlog` runs a pinned version of it through `npx`. The format of `backlog/`, the board, and the commands for tasks, questions, decisions, documents and milestones are its own.

**New here:**

| File | What it is |
|---|---|
| `.claude/skills/next-task/` | Takes the one next ready task to one pull request: claim, plan, build, check, close. Also what a status says, a task for later, the same id twice, the Shape task, questions and decisions |
| `tools/clean-up`, `tools/clean-up.test.mjs` | Removes the worktree and local branch of each merged task, and leaves anything that may exist nowhere else |
| `tools/backlog` | The pinned Backlog.md |
| `AGENTS.md` | The rules: who decides, where each fact lives, how work moves, and how several agents work at once |
| `backlog/config.yml` | The statuses, with To verify, and the task prefix |

## Start a repository from it

1. Copy every file into the new repository, hidden ones too. Leave out `LICENSE` as well, and choose your own; keep `.specify/LICENSE`. Keep `.agents/skills` a link to `.claude/skills`. Leave out this README and write your own.
2. Replace each placeholder below. Each is spelled one way, so one search finds all of it: `grep -rn "{{" .` The `{{ inputs.… }}` in `.specify/workflows/` are Spec Kit's own and stay.
3. Make the first task, "Write the constitution", and write it with `/speckit-constitution`. `.specify/memory/constitution.md` is the blank template until then.
4. Set the repository on GitHub to delete a branch when its pull request is merged. `/next-task` relies on it.
5. Run `node tools/clean-up.test.mjs`.
6. Commit and push to `main`. `/next-task` lists what can be taken from `origin/main`, so it works after this first push.

## What to set

| Placeholder | What goes there | Where |
|---|---|---|
| `{{project}}` | The project's name | `AGENTS.md`, `backlog/config.yml` |
| `{{prefix}}` | The task prefix in lower case, such as `abc`. A task is then `abc-7`, and its branch has the same name | `backlog/config.yml`, `AGENTS.md`, the skills, the tasks template |
| `{{PREFIX}}` | The same in upper case, as the tool prints an id | The skills, the tasks template |
| `{{owner/repo}}` | The repository on GitHub | `tools/clean-up`, `tools/clean-up.test.mjs` |
| `{{maintainer}}` | The maintainer's GitHub login | `AGENTS.md` |
| `{{what the project is, in two or three sentences}}` | That | `AGENTS.md` |
| `{{required reading}}` | The documents to read before work, one bullet each | `AGENTS.md` |
| `{{checks}}` | The commands that must pass before a commit that changes code | `AGENTS.md`, under Checks. The skills link to that heading, so keep its name |
| `{{rules for code}}` | The rules for code, or where they are written | `AGENTS.md`, under Checks |

Not placeholders, but yours to set:

- **A repository with no code yet** has no checks. Say so under Checks in `AGENTS.md`, and that the pull request with the first code brings them. Keep the heading.
- **Build folders.** `tools/clean-up` has a list named `spare`. Add what a build makes again, so that it is no reason to keep a merged worktree. Add a case for each to the test.
- **The port of the board,** `default_port` in `backlog/config.yml`, if several repositories show their board at once.
- **Specs from before this flow.** The template is for a repository that starts with the flow. One that has older specs has to write for itself what stands in for their missing milestone, plan of tasks and "Shape ..." task.

## Choices made here

Each can be made the other way. The steps then need the change too.

- **A status To verify,** for a task whose next move is the maintainer's try. Without it, such a task stays In Progress.
- **A milestone for each feature,** named like its directory in `specs/`. Phases of a roadmap are not milestones.
- **The order inside a feature is by the label `phase-N`,** with accepted findings first.
- **Principles carry numbers,** and a task that touches one names it in its criteria.

## Credits

- [GitHub Spec Kit](https://github.com/github/spec-kit), by GitHub, Inc., under the MIT licence. The steps, scripts and templates are theirs.
- [Backlog.md](https://github.com/MrLesk/Backlog.md), under the MIT licence. The backlog, its board and its commands are theirs.

## Licence

MIT, in [`LICENSE`](LICENSE). The files that come from Spec Kit keep their own MIT notice, in [`.specify/LICENSE`](.specify/LICENSE).
