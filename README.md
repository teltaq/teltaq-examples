# Teltaq examples to import

[![CI](https://github.com/teltaq/teltaq-examples/actions/workflows/ci.yml/badge.svg)](https://github.com/teltaq/teltaq-examples/actions/workflows/ci.yml)

Ready-made agents, workflows, apps and suites for [Teltaq](https://teltaq.com), as files you
**import** in a click. Each one shows a different way of putting Teltaq's parts together, and
each is ordinary once imported: change it like anything you made, run it on your own models.

| File | Kind | What it shows |
|---|---|---|
| [Meeting notes to actions](exports/agent-meeting-notes-to-actions.teltaq.json) | Agent | A focused agent with a strict output format and no tools |
| [Web researcher](exports/agent-web-researcher.teltaq.json) | Agent | Marketplace tools (Web Search, URL Fetch) and citations |
| [Blog writer and editor](exports/workflow-blog-writer-and-editor.teltaq.json) | Workflow | A **sequential** workflow: one agent drafts, the next edits to a style guide |
| [Support triage](exports/workflow-support-triage.teltaq.json) | Workflow | A **router** workflow: each message goes to the billing, technical or account specialist |
| [Job description](exports/app-job-description.teltaq.json) | Form app | A **graph** of steps: a draft and an inclusive-language review run in parallel, then a final step uses both |
| [Content studio](exports/suite-content-studio.teltaq.json) | Suite | Two apps where the second reads the first's output, shared instructions, and a **weekly automation** (arrives paused) |

More files to import: code tools and an agent and app built on them in
[teltaq-code-tools](https://github.com/teltaq/teltaq-code-tools), and an agent with HTTP tools in
[teltaq-northwind-api](https://github.com/teltaq/teltaq-northwind-api).

## What you need

A Teltaq account on the **Pro** or **Team** plan. The Web researcher also needs a key for the Web
Search Marketplace tool, which you enter while importing.

## Import a file

1. Open a file above and choose **Download raw file**.
2. In Teltaq choose **Import** on the Tools, Apps & Suites or Build with AI page, and pick the file.
3. Read what it will create. You can change names, prompts or anything else here (no AI is involved).
4. **Set up and create**: choose a model for each agent, and enter any keys the file asks for.
5. **Create**. Everything is made at once, or nothing is.

Nothing imported runs on its own: apps and suites arrive as **drafts** (publish them when you're
happy), and automations arrive **paused**. **Remove what this created** on the import takes it all away
again.

## Try them

| Example | Try |
|---|---|
| Meeting notes to actions | Paste rough notes: *"Sam will send the budget by Friday. We agreed to move the launch to May. Who owns the press release?"* |
| Web researcher | *"What changed in the latest version of Python, and when was it released?"* |
| Blog writer and editor | *"A post for small business owners about writing better invoices"* |
| Support triage | *"I was charged twice this month"*, then *"The app crashes when I upload a photo"* |
| Job description | Run it with its sample inputs: the review catches "young, energetic rockstar" and the degree demand |
| Content studio | Publish both apps and the suite, run it with a topic, then look at the **Outputs** tab. Resume the automation when you want it weekly |

## Make your own

Export anything you built in Teltaq (**Export** in its editor, or the download icon in its list) to
share it as a file like these. Secrets never travel: a file holds no API keys, passwords or tokens,
and an export that finds one in your prompts or code stops and tells you where.

To add an example to this repository:

1. Write `bundles/<kind>-<name>.json` as `{"kind": ..., "requires": {"features": [...], "listings": [...]}, "blueprint": {...}}`.
   An exported file's `blueprint` is a good starting point.
2. `python scripts/build_exports.py` writes the file to `exports/` in Teltaq's format (canonical JSON with
   a SHA-256 of the blueprint).
3. `python -m unittest -v` checks every file's format and that no credential slipped in.

## Learn more

- [Export & import](https://teltaq.com/docs/export-import), [agents](https://teltaq.com/docs/agents),
  [workflows](https://teltaq.com/docs/workflows), [apps](https://teltaq.com/docs/apps) and
  [suites](https://teltaq.com/docs/suites)
- More samples: [github.com/teltaq](https://github.com/teltaq)

## Licence

MIT. See [LICENSE](LICENSE).
