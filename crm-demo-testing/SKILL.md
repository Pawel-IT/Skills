# CRM Demo Testing

Test the CRM demo as a real user, using merged pull request history as the test list. The full runbook with site specific setup lives in ~/workspace/crm-test/CRM-TESTING-WORKFLOW.md and in the CRM Testing Workflow Space. Read that runbook first on any run, it holds the current site, login, forwarders and report paths.

## Set up the working route

- Check Tailscale shows Connected, then reach the dev site only through the tunnel proxy or the local forwarders in the runbook.

- Do not use the cloud browser for this site, it cannot resolve the tailnet hostname and cannot take a proxy with auth.

- Use Playwright with the Chromium it installs, plus the host resolver rules from the runbook, and load the real hostname URL.

- Restart a forwarder from its script in ~/workspace/crm-test/ when it is not listening, then verify the login page returns 200 before testing.

- A VM/runtime restart wipes the pip-installed `playwright` package (browsers stay cached). Reinstall with `pip install --user --break-system-packages playwright` and run scripts with `PYTHONPATH=/home/hatch/.local/lib/python3.12/site-packages`.

- `page.goto` can time out on `networkidle` and `domcontentloaded` for some pages (Vite dev WebSocket stalls the load event) even while the site is up — use `wait_until="commit"` plus a manual wait.

## Build the test list from PR history

- List closed pull requests for Pawel-IT/CRM_Filament through the GitHub connector, newest first, and take merged PRs as the test queue.

- Re-check page 1 of closed PRs before finishing each section, features ship to the dev site while testing runs.

- Test functionality first, then users and permissions only when usage room remains.

- Stop at the usage target the user sets for the run, and check usage with `subscription-status status` before each new section.

## Test as a real user

- Add, edit, delete, change settings and verify the change sticks after a reload, then revert test values that touch real demo data.

- Upload the sample files in ~/workspace/crm-test/ and try imports, including a bad row, to see how the app reports errors.

- Try edge cases such as empty required fields, very long names, duplicate emails, invalid or past dates, double submits, back and forward after a delete, and the same record open in two tabs.

- Prefix test records per agent so parallel runs do not collide or delete each others records.

- Treat bad UX as a test failure even when the backend behaved correctly, unclear buttons, confusing layout, missing or vague error messages and silent failures all count.

- On every page tested, note the debug bar Queries count (and request time) in the report, and flag any page well above the run's typical count — roughly 2x the median, or over ~200 queries — as a possible N+1 / performance issue. Log any other debug bar info that looks useful too — request time, memory, Livewire count, slow queries — kept short, one line per page.

- Save every Playwright script in ~/workspace/crm-test/ under the area folder for what it tests, with a header comment naming the test, route, date, and related PR or failure.

- In Playwright scripts, use stable references as much as possible: get_by_role, get_by_label, get_by_test_id, and get_by_placeholder first. Avoid fragile selectors such as exact text matches, CSS class names, nth() indexes, and XPath. Fall back to a fragile selector only when no stable reference exists, and note the fallback in the script header.

## Test permissions by role

- Test each role with a user account that holds that role, such as Super Admin, Admin, Project Manager, Estimator and Read Only.

- Use existing users where possible, or create test users and assign the role, and revert role changes to real users when done.

- Never change the pawelmesa account, changing it locks the tester out.

- Record what each role can and cannot do, and whether the UI clearly shows why.

## Report live and short

- Keep a main report plus one report per area, all in ~/workspace/crm-test/, and a separate failures file.

- Write one line per action with the route and PASS or FAIL, and update the report after each test, not per section and not at the end.

- Add at most one or two short sentences of detail, only when you added or submitted a file or specific data.

- Append failures to the failures file immediately, with repro steps, the URL, and expected versus actual. Add a `Test:` line to each failure naming the Playwright script that reproduces it (or "Test script: not identified" if there is none).

- Do not post anything to GitHub without the users explicit approval for that post, the report file comes first.

## Use Orca only through the coordinator

- Verify in the browser first, and ask the bot for a database check only when a browser result is wrong, unexpected, ambiguous or silently failed.

- Subagents never message Orca themselves, they log DB CHECK NEEDED in their report and the main agent batches the questions into one message to bot:CRM through ~/workspace/orca/orca.sh.

- Verify delivery with one read of the bot Home Chat transcript, the bot does not always reply and no reply is not a failure, never poll or wait for a reply.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for listing merged and open pull requests to build the test list.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
