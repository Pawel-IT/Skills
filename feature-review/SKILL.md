# Feature Review

Review a feature that shipped in the CRM over the last few days: one code review per merged PR, a real-user browser walkthrough of the feature as an exec and as a project manager, and tests of the AI assistant's reads of the feature. The deliverable is a single report file. Nothing gets posted to GitHub unless the user explicitly asks for a specific post.

The user names the feature (for example "Portfolio" or "Risks"). If they only name the area, confirm the PR list you find before starting the deep work; do not guess the scope.

## 0. Ask first

Before starting, ask the user two things (one question, both answers):

- **OCR rules?** Whether to apply the OpenCodeReview rules in §2 (default yes). If no, the per-PR reviews still verify against main and still flag duplication and double-writes first — only the OCR rule checks are skipped.
- **Which roles to test as?** Which personas for the browser walkthrough in §3 (default: exec and PM). Offer the lenses the feature has (for example PM, exec, estimator, superintendent) and let the user pick one or more, or name a specific demo user. The assistant tests in §4 use the same roles where the assistant supports them.

Do not start the review until both are answered or the user accepts the defaults.

## 1. Scope the PRs

- List closed pull requests for Pawel-IT/CRM_Filament through the GitHub connector, newest first, and take the merged PRs whose titles belong to the feature area, within the date window the user gave (default: the last few days).
- Archive-only PRs have no code — note them and skip them.
- Related-but-separate work (assistant reads, other pages, other features) is out of scope unless the user includes it. Record the boundary in the report so the user can see what was excluded.
- If a numbered slice is missing from the list (for example Risks slice 1), find it from the feature's OpenSpec change `tasks.md` or git history before declaring the set complete.

## 2. Code review, one per PR

Clone the repo to the VM first and review the local checkout — do not hammer the GitHub API with a `search_code` / `get_file_contents` call per file. The Dec 9 Portfolio + Risks review hit HTTP 429 mid-run and left 22 of 35 PRs unreviewed because every check went through the API.

- Clone (or fetch) Pawel-IT/CRM_Filament into `~/workspace/crm-filament` and check out main. The Oct 8 snapshot that used to live there is stale — replace it with a fresh clone, never review from it. Use the API only for PR metadata: `list_pull_requests` for the list, and each PR's head/base SHAs.
- Get each PR's diff locally: `git diff <base>...<head>` (or `git show <merge-commit>`), and read code with `rg` and `git show <sha>:<path>` instead of `search_code` and `get_file_contents`.
- Verify claims against the local main checkout, same as before.
- Clone needs a git credential for Pawel-IT on the VM (`gh auth login` once, or a credential helper wired to the connected account). Until that exists, fall back to the API in small batches and stop on the first 429 — do not retry, switch endpoints, or keep going.

Load the review rules first, if the user wants OCR (see §0): every file in `.opencodereview/rules/` on main (actions, blade, components-layout, data-objects, filament, livewire, models, php-house, policies, queue-notifications, tests, _shared-notes). Also `docs/fable_review.md` if it reads as review guidance. Apply the rules; where a rule and the PR disagree, say so with the rule named.

For each PR, through the GitHub connector (`pull_request_read` get / get_diff / get_files):

- Do not trust the PR description. Verify the key claims against the actual code on main with `search_code` and `get_file_contents`.
- Check the actual code against main first for duplication of existing behavior and double-writes. Flag those above all else.
- Then check: architecture (right module and layer, per the OCR rules), correctness risks (permissions and visibility, tenant scoping, N+1 or query-count problems where the diff touches queries, edge cases), and tests (do they cover the new behavior or only the happy path?).
- Verdict per PR: clean / minor findings / needs attention, with file:line evidence for every finding. Keep each review tight — a short verdict paragraph plus findings, no padding.

Delegate with a coordinator when the PR count is large: one coordinator, at most three parallel children (one batch each), coordinator synthesizes the report itself. Children never message Orca and never write to GitHub.

## 3. Browser walkthrough as a real user

Read the runbook first: `~/workspace/crm-test/CRM-TESTING-WORKFLOW.md` (and the `crm_demo_testing` skill). Reach the demo only through the tunnel forwarders — never the cloud browser, which cannot resolve the tailnet hostname. Save scripts under `~/workspace/crm-test/` grouped by area with the header comment the runbook requires, and screenshots under `~/workspace/crm-test/screenshots/`.

Walk the full feature once per role the user picked in §0 (default: exec, then PM). An exec pass asks what the business needs to know; a PM pass asks what to do today. Use the feature's own persona/lens switcher where one exists. Cover every surface the PRs touched. Read-only walkthrough first; only try a data-entry path if you need it to answer the data question, and revert anything you change. Never change the pawelmesa account, never finalize anything, no destructive changes.

Answer each of these with evidence from the walkthrough, not from code:

- **Worthwhile:** does it answer a question an exec or PM actually asks daily? What decision does it change?
- **Will it be used:** how many clicks to value, is it a natural landing spot or a detour, does it replace a spreadsheet, standup, or status meeting, or duplicate one?
- **Friction:** navigation, load time (note debug-bar query counts per the runbook — flag roughly 2x the run's median or over ~200 queries), confusing labels, dead ends, mobile behavior.
- **Data likelihood:** what data does the feature need to be useful? Where does each piece come from, how hard is it to keep current, and what does the page show when data is missing (blank vs zero vs an honest "needs data" state)?
- **Role fit:** do exec and PM actually see different, useful things, or the same page with a different label? Is the persona/lens switcher discoverable?
- **Trust:** can a user trace a number back to its source (click through to the record), and do the same numbers agree across the feature's pages?
- **Actionability:** does it tell the user what to do next (who to chase, what to fix), or only show numbers?
- **Learnability and findability:** how long until a first-time user understands what the feature does and what information it provides — is the purpose obvious from the page or does it need explanation? How hard is it to find — where does it live in navigation, would a user stumble on it in their normal flow? Does the page read at a glance (is the first thing the eye lands on the most important thing?), do labels mean something to a non-developer, and is anything jargon or ambiguous? Note anything that needs a tooltip, a doc, or tribal knowledge to interpret.
- **Anything else that matters for whether this gets used** — empty states, stale-data signals, permission surprises (for example what a viewer without a permission actually sees).

Where the browser disagrees with the code review, the browser wins.

## 4. Test the AI assistant against the feature

Ask the assistant the questions a PM or exec would actually ask about the feature, one per tool area the assistant-read PRs shipped, and verify each answer against the actual feature page or job data in the browser — the browser is the source of truth, not the assistant's word. Keep it to a small set of targeted questions, no repeat sweeps.

Criteria: are the answers correct and grounded in real data (no hallucinated numbers or jobs)? Does it cite or link to the source it used? Does it add anything the feature page doesn't already show, or just restate it? Does it understand the feature's concepts (for example risks vs issues vs health signals), or blur them? Where does it fail, hedge, or refuse?

## 5. Concept-overlap analysis

When the feature overlaps an existing concept (the classic case: Risks when Issues already exist), answer from the code, not from the feature's own description: read the new concept's spec and model and the existing concept's spec and model, then say what the new concept is that the old one is not (or vice versa), where they overlap or duplicate, what will confuse a user, and whether they should be merged, kept separate with clearer naming and UX, or kept as-is. Give a concrete recommendation.

## 6. Report

One markdown file, named `<feature>-review-YYYY-MM-DD.md` in `~/workspace/`, with:

1. One section per PR, in numeric order (verdict + findings with file:line evidence).
2. Browser walkthrough findings, by the criteria in §3.
3. Assistant test findings, by the criteria in §4.
4. Concept-overlap analysis (§5) where applicable.
5. UX gaps and additions in priority order, with the concrete change each one needs.

Read-only on GitHub throughout: never post a review, comment, issue, or label, and never change code. The report file is the deliverable; the user decides what (if anything) gets posted. Keep usage minimal — diffs first, deep-dive only where the diff warrants it, one targeted browser pass per persona, one question per assistant tool area.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for listing pull requests and reading diffs.
- [CRM Demo Testing](./crm_demo_testing/SKILL.md) (local skill) and `~/workspace/crm-test/CRM-TESTING-WORKFLOW.md` for the browser route to the demo.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
