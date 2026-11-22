# brijr/skills

Personal skills for product interfaces, software design, and evidence-backed delivery. Choose the skill matching the actual task; there is no mandatory sequence of skills.

```bash
npx skills add brijr/skills
```

## Choose a skill

| Task | Skill |
| --- | --- |
| Design interfaces, ownership, or data flow for new behavior | `software-design` |
| Deep structural maintainability review | `thermo-nuclear-code-quality-review` |
| After frontend work, render the changed UI, check it visually, and fix design defects | `verify-design` |
| Audit and refine the full interface for spacing, alignment, proportion, and hierarchy | `design-goal` |
| Resolve product journeys, roles, or handoffs across screens | `product-design` |
| Apply restrained visual principles | `ui-principles` |
| Assess PR readiness or perform authorized release steps | `review-pr` |
| Summarize verified shipped work | `what-shipped` |
| Draft an auditable agent goal | `write-goal` |
| Have the agent ask you what it needs before guessing | `ask-me` |
| Add WebMCP tools to an existing web app | `webmcp-implementation` |

Ordinary explanations need no coaching skill. Styling corrections need no product-design phase. A critique-only request stays read-only; approved implementation continues without repeated approval. Review, merge, deployment, and external messages remain distinct authorizations.

## Install

Other users can install selected skills using their agent's skill installer and the relevant directory in this repository. Each skill is standalone; supporting references travel with its folder.

### Personal maintained installation

This machine uses `/Users/brijr/projects/skills` as the source checkout. The owned skill directories in `~/.agents/skills` link to that checkout, and `~/.codex/skills` links through `~/.agents/skills`. Edit and review changes in the checkout so installed skills cannot drift from source.

Do not use a package-based reinstall to overwrite these links. Before a managed reinstall or relocation, preserve any changes, inspect the existing targets, and explicitly reconcile the installation layout. Third-party and plugin-managed skills are maintained separately.

`redesign`, `refactor-ui`, `design-loop`, `calm-ui`, `craft-ds`, `clean-up`, `pragmatic`, and `explain` were removed; delete any old installation links to them rather than keeping them as competing skills.

## Working conventions

Descriptions identify capability and activation boundaries. Entrypoints keep decision-critical constraints; references provide conditional examples or operating modes. Preserve user intent and scope, use proportional verification, and avoid mandatory skill handoffs.

`design-goal` inventories the full interface and continues until the completion gate; agent visual checks are not a user design verdict. `verify-design` is a scoped look at the surfaces just changed, not a coverage campaign.

## Validation

Run the skill-creator validator on each changed skill and check local references and installed links. `pnpm eval` runs the repository's model-backed evaluations using `ANTHROPIC_API_KEY` and optional `ANTHROPIC_MODEL`; keep credentials outside version control.

The workflow evaluations judge requested-stage behavior against concrete scenarios. They do not prove tool execution or end-to-end agent behavior: they evaluate generated responses. Code-generation evaluations remain separate. Missing credentials mean model evaluation is unverified, not passed.
