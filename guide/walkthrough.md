# Harbor Notes · From a bug report to a release decision

[Agentic Prism](../README.md) · [Guide index](index.md) · [Screen directory](screens.md)

A field journal exports sightings from the wrong team. Follow a single ticket through the Desktop workspace and decide what evidence you would need before shipping a fix. All of the names and records are fictional.

[![Harbor Notes Team Board with planned work, an active offline check and review cards](../assets/screens/board.png)](03-delivery.md#team-board)

*The seven cards belong to a fictional field journal called Harbor Notes. Open the [board guide](03-delivery.md#team-board) to learn how a ticket moves, what can block it and who can act next.*

## Start with one change

A survey crew filters a journal to **North team, Harbor Point, 4 May**. Its CSV should contain two sightings, one from each page. Imagine the export ignores the filter. How would you fix it without exposing another team’s records or a researcher’s private notes?

1. **Open the right checkout.** [Register a folder](01-start.md#register-project), confirm the Git branch and check [who can work on it](01-start.md#project-setup). Keep local changes you care about safe before delegating.
2. **Ask Codex to investigate.** [Connect your account](01-start.md#codex-connection) or [start in standalone Codex](01-start.md#standalone-codex). Share the smallest relevant file context. Ask where the filter is applied and what would prove it works. Keep the first exchange read-only.
3. **Record the decision.** [Write acceptance criteria](01-start.md#codex-workflow) for all matching rows, an empty result, restricted access and private fields. Use [Focus](03-delivery.md#focus) for a private task or [Team Board](03-delivery.md#team-board) to coordinate work.
4. **Build and examine the change.** Edit the code in [Programming](04-development.md#editor) or authorize an [implementation attempt](03-delivery.md#implementation). Inspect the diff and the exact candidate revision. A planning scan alone does not implement a fix.
5. **Compare expected and actual output.** Check [the source rows](04-development.md#sql-editor), run [tests](05-quality.md#test-workbench) against disposable data and inspect the downloaded file. Check both the permitted and denied cases. [Watch the export in Playwright](05-quality.md#browser-tests). If it passes but feels slow, [compare repeated request timings](05-quality.md#performance) with the same filters and test data.
6. **Choose what ships.** Review [candidate evidence](03-delivery.md#verification), [select the release contents](03-delivery.md#release-package) and verify [Test](03-delivery.md#test-deployment) before approving [production](03-delivery.md#production). Check the destination after deployment.

[![An unsent review request under the JavaScript export function in Programming](../assets/screens/prompt.png)](01-start.md#choose-chat)

*The project chat shows a draft with **Ask before actions** selected. The code only formats rows it receives. A review still needs to find out who selected those rows and checked team membership.*

## Find a feature while you work

Use **Control + K** on macOS or **Alt + K** on Windows to open the [Control Panel](01-start.md#control-panel). Try `/boards export` to find the Harbor Notes ticket or `/docs backup` to find guidance. The **?** beside a feature opens its article in place. Choose **Open in Documentation** for the full reader. The [topic index](index.md) also lists the corresponding Desktop help links.

[![Control Panel returning HN-101 for a search for export on the board](../assets/screens/search.png)](01-start.md#control-panel)

## Decide how much to automate

| Your decision | Where it takes effect | What to check afterwards |
| --- | --- | --- |
| Ask a question or get a plan | [Chat and models](01-start.md#models) | Check the selected project, files, provider and action approval. |
| Let Prism monitor activity | [Monitoring and check-ins](01-start.md#monitoring) | Check the interval, usage limits and whether planning is allowed. |
| Turn ideas into tasks | [Planning and transfer](02-planning.md#plan-transfer) | Read the proposed items and confirm which reached the board. |
| Authorize coding work | [Autonomous coding](03-delivery.md#codex-automation) | Verify the eligible project, worker, branch, capacity and stop controls. |
| Accept a change | [Verification](03-delivery.md#verification) | Match the ticket and attempt to a specific diff and test result. |
| Change a live system | [Production](03-delivery.md#production) or [publishing](08-growth.md#publishing) | Confirm the target, authority and an observable result at the destination. |

[![Operations map showing Harbor Notes cards at different stages, including work that is waiting](../assets/screens/map.png)](06-operations.md#operations-map)

*The map shows where a card is waiting. Check its latest activity before retrying. [Troubleshoot a blocked task](03-delivery.md#blocked-work) or [recover a failed run](03-delivery.md#failed-runs).*

## What counts as evidence?

The `sightings` table has four synthetic records. The query below selects exactly **N1 and N2** for the North team at Harbor Point on 4 May. Use those IDs to check the export across both pages. A matching query is one check. It cannot prove the download respects permissions.

[![SQL editor returning N1 Sandpiper and N2 Common seal for the North team survey](../assets/screens/sql.png)](04-development.md#sql-editor)

We ran three Playwright checks locally and imported the results into the sample workspace. They cover the journal page, the omission of a private field and a header-only empty result. The full filtered download, cross-team denial and production deployment remain **exercises** in this walkthrough. [Read the evidence notes](screens.md#evidence) before using a test count or screenshot to make a release decision.

[![Three passing Playwright cases in the Harbor Notes testing workspace](../assets/screens/test-results.png)](05-quality.md#browser-tests)

## Know what stays on each computer

- **Desktop** uses your local files, installed tools and project configuration. Git tracks code. [Review what is stored](06-operations.md#project-context) and [prepare a backup](06-operations.md#backup) before moving machines.
- **Codex and other providers** can process the context supplied to them. GitHub sign-in, model access and permission to change a project are separate decisions. [Review data sharing](06-operations.md#data-sharing) before sending files, prompts, calls or diagnostics.
- **Agentic Prism Server** is optional. It coordinates shared work and project findings. Each computer needs its own checkout and tools. [Compare Server and Desktop records](07-collaboration.md#server-overview) when they appear to disagree.
- **[The Developer Market](developer-market/README.md)** lets you share a profile separately from the project. Check your audience before publishing any evidence.
- **[The Extension Market](extension-market/README.md)** lets you discover tools. Review the package before opening it in Desktop. [Report problems with either Market](../README.md#support) in the shared tracker.
- **Connected services** have their own permissions. Check [profile visibility](08-growth.md#marketplace), [publishing controls](08-growth.md#publishing) and [extension permissions](08-growth.md#extensions) before sharing.

[Back to Agentic Prism](../README.md)
