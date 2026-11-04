# Build prompts

One file per batch, named in kebab-case after the batch (`pause-menu.md`). The name becomes the branch `claude/<batch>`, the report file name and the PR title.

## Structure
1. **Goal:** what the batch delivers, in a few sentences.
2. **Ground rules:** batch name, one commit per numbered section, and what is out of scope.
3. **Numbered sections:** each separable, each one commit step.
4. **Design calls:** a table of decision, verdict, status and "reopen if". The agent records each in the ledger.
5. **Constraints to keep:** principles the batch must not break, and a request to report any call that strains one.
6. **Tests and sweeps:** the tests to add, and a seeded script that exits non-zero on failure.
7. **Report, then stop.**

## Rules for writing prompts for coding agents
- One batch at a time; assume it starts from `main`.
- Each section can be reverted without breaking the next one.
- Leave git mechanics to the code guide, not the prompt.
- Say what the agent must not touch.
- Ask for a report that separates what was run, what only tests cover, and what was not verified.
- End with "stop and report; do not start the next batch".
- Move finished prompts to `docs/prompts/done/`.
