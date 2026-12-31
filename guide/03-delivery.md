[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-3)

# From a board card to a verified release

A field researcher needs a CSV file of all sightings matching the current date, station and team filters in **Harbor Notes**. Include every matching page and exclude private notes. This chapter follows that request through planning, implementation, review and delivery. The names and acceptance criteria are examples. Use the actual findings, revisions and test records from your project when deciding whether to ship.

| I want to… | Start here |
| --- | --- |
| Split the work and give it an owner | [Team Board](#team-board) · [Status guide](#status-language) · [Agents](#agents) |
| Try a private coding task | [Focus](#focus) · [Prompt library](#prompt-library) |
| Start, limit or stop a work loop | [Automation choices](#codex-automation) · [AI Intake](#work-intake) · [Schedules](#automation) |
| Resolve a wait or a failed run | [Blocked work](#blocked-work) · [Implementation](#implementation) · [Failure Analysis](#failed-runs) |
| Decide whether the change is ready | [Verification](#verification) · [Git history](#git-history) · [Release selection](#release-package) |
| Deploy the reviewed version | [Test](#test-deployment) · [Stable and production](#production) |

<a id="team-board"></a>
## Create and track work on Team Board

A **Story** groups a goal. A **Story Item** describes a piece of work with its own acceptance criteria, owner and status. An investigation can resolve a question without a code change. A branch plan records what code should change, in what order and how to prove it.

![Team Board in Agentic Prism Desktop](../assets/screens/board.png)

*Harbor Notes has seven cards. HN-101 is ready, HN-104 is in progress and HN-107 needs a decision. A column can group several card statuses.*

1. Select the project and open **Team Board**. Choose **Plan and edit** if shown. Check whether the board is local, connected to a server, paused or read-only. Read-only access lets you inspect the work but limits changes.
2. Expand **GitHub repository**. Enter the owner and repository matching the registered origin, then choose **Connect and verify**. **Create private repository** creates a remote repository. Use it only when you intend to create one. An empty repository needs its first commit.
3. In **Planned**, select **Add card**. Set a short title, choose the kind and add the details below. Open the saved title to edit the task. Include the outcome, acceptance criteria, prerequisites, tags and color.
4. Open **Workload** to see commitments by person and stage. Choose **Team member** and **Save task**, or use **Assign to me** on eligible work. On a shared board, wait for the server to confirm the claim before starting. Check the [implementation agent](#agents) separately.
5. Search by title, ticket, owner or tag. Adjust the visible columns where available. Use **Recent activity** to check who changed the task and **Activity** to follow or download the project log. Running work locks ordinary edits. Shared cards cannot be deleted here.

### When the behavior is undecided

Create an **Investigation** such as “Should CSV export include all matching pages or just this page?” Move it to **In progress**, collect examples and record **Findings and decision**. For this walkthrough, assume the team selects *all sightings the signed-in team member can view across all matching pages, excluding private notes*. Move it through **In review** to **Concluded** with the appropriate reviewer. Use **Create linked Branch plan** for the implementation so the decision stays traceable.

### When the scope is clear

Choose **Branch plan**. Verify the proposed name and branch type. Available types include `feature`, `fix`, `hotfix`, `refactor`, `docs`, `test` and `chore`. Provide up to 50 planned commits in order, one line per intent and criterion with a vertical bar between them.

```text
Export filtered sightings | Apply date, station and team filters across every page
Keep the CSV format | Preserve the header and round-trip commas, line breaks and quotes
Add regression coverage | Check empty results, private notes and denied cross-team requests
```

Use [Git history](#git-history) to attach real commit evidence. Planning the commits alone does not create them. Reconcile older cards with a delivery plan if Prism requests it.

**Moving many tasks.** Where **Import / Export** is available, export a copy first. A JSON import accepts up to 1,000 tasks. A matching ticket updates the supplied fields and a new ID can create a card. Inspect the result before anyone edits imported work. **Revert last import** depends on the tasks remaining unchanged and the dependencies being safe to reverse.

<a id="status-language"></a>
## Read the status in context

![Ticket details in Agentic Prism Desktop](../assets/screens/ticket.png)

*HN-101 separates the export request from its acceptance criteria. The criteria exclude private notes and other teams’ sightings.*

The same task can be accepted locally while its release still waits for Test. Check the card, its latest attempt and the exact code version together.

| What you see | What to check next |
| --- | --- |
| Planned, Intake or Ready | Planned groups work at different levels of preparation. Intake captures work. Ready makes a sufficiently specified item eligible for checks. Look in AI Intake for the actual pickup decision. |
| Queued | A request exists. Check for an available worker and whether the project already has an implementation. |
| In progress or Live | Inspect the attempt, last meaningful output and heartbeat. A refreshing view alone cannot confirm progress. |
| Blocked or Needs Input | Read the required decision, permission or dependency. Record what would clear it. |
| In review | Compare the work with its criteria. Use **Send To Review** for QA, **Product Review** for sign-off, **Block / Request Input** for a decision or **Return Ready** for rework where offered. |
| Done | The team has accepted the local result. Check Git and release evidence for distribution status. |
| Ready for testing | A reviewer has confirmed the plan and its Development integration. Select it for a candidate. |
| Release Branch | The managed candidate points to a specific revision. Check the review package and the Test destination. |
| Test deployed or Test Verified | Confirm the Test proof names the exact candidate before approval. |
| Released | An internal release can set this status. Check **Deployment confirmations** to establish what is running in production. |

**Time remaining.** Fewer than two comparable verified samples give a learning estimate. Two to four gives a rough estimate and five or more gives an expected range. Account for queue time separately. When work is waiting, use the stated reason instead of estimating from a countdown.

<a id="agents"></a>
## Choose the people and agents responsible

![Project agents in Agentic Prism Desktop](../assets/screens/team.png)

*The Harbor Notes roster shows the project lead. Use Coverage Guide to look for missing roles.*

The team member is the human owner. The implementation agent supplies a role, skills, instructions and boundaries for a coding attempt.

1. In **Team roster**, select the project. Compare **Coverage Guide** and **Codex Bindings**. Starter profiles include Codex Lead for coordination, Riley for development, Morgan for product, Tessa for QA, Quinn for usability and Nova for growth. Names and availability can differ after customization.
2. If a role is missing, open **Maintenance**, verify **Team scope**, then **Review Starter Roles**. Inspect **Review Safe Repair** before applying any changes. Review conflicting profiles individually.
3. Use **New agent** or **Edit**. Set project, identity, assignment, role, experience, direction, skills, personality, responsibilities and boundaries. Preview the avatar. Choose **Launch Agent** or **Save Team Profile**. Pause an unavailable profile under **Status**.
4. On a local task, open **Implementation agent** and **How Prism chose**. Keep **Let Prism choose at dispatch** or choose an available agent. For the CSV example, select someone who understands both access rules and file export. If the assigned profile becomes unavailable, update the selection before retrying.
5. Compare **Last dispatched to** with the actual attempt. Use the **Agent Team Optimizer** schedule to refresh guidance based on the project framework, commands and board.

Skill match, workload and comparable outcomes affect recommendations. Record first-pass acceptance, review time, intervention and later regressions. Feedback changes recommendations and instructions without retraining the model.

<a id="focus"></a>
## Use Focus for one private coding task

Focus is useful when you want to examine a proposed change before integrating it. Verify the project repository on Team Board first.

1. Choose **AI Chat → Coding tasks** or **Create coding task** on a reply. Pick a template or an existing task if helpful. **Create private task** saves the draft without spending model allowance.
2. Under **Brief**, refine the outcome, scope, acceptance criteria, checks and open questions. Choose **Save draft**. Inspect **Context used**. If the product brief or backlog has changed, refresh project context and create a fresh brief.
3. In **Chat**, use **Add project context** to preview a saved file, diff or error. Explicitly include the relevant preview in the message. Keep private details out of the fields you intend to publish.
4. In **Implementation**, choose **Preview starting revision**. Verify the project, branch, saved brief version, commit and local edits. Commit any required dependencies and preview again. Unsaved buffers and uncommitted changes stay outside the starting revision.
5. With development permission, review the publication confirmation and choose **Start implementation**. This creates a high-priority Ready card containing the saved title, outcome, scope and criteria. The private conversation and ordinary attachments stay separate. Check the audience on a shared board.
6. Review **Test results** and the changes. For a verified candidate, expand **Prepare the candidate for manual Git review**. Preview the branch, confirm its revision and choose **Create local review branch**. Open **Git Management** to inspect it. Your working branch, staged files and manual edits stay in place. Integrate and publish separately.

The default queue allows three waiting submissions per project for 60 minutes. **Cancel waiting task** is available before claim. Check the original request before resubmitting. For changed scope or a different starting revision, use **Revise in a new brief**.

<a id="prompt-library"></a>
## Improve a reusable brief

![Prompt library in Agentic Prism Desktop](../assets/screens/prompt-library.png)

*Review the selected version of Diagnose a bug and its instructions before building a private brief.*

Use **Prompt library** when several tasks miss the same requirement. For Harbor Notes, the team might add “Test a second account that cannot see the selected sighting.”

- From a private task, open **Browse versions, comparisons and observed outcomes**. Filter by **Mode** and **Task type**. Inspect the active scope, acceptance criteria and verification. Try **Build a private brief** where offered.
- **Fork an editable draft**, give it a version, change one instruction and choose **Save draft version**. **Run fixed comparison** checks the same ten cases, including four held back from drafting, without a model call. It measures the structure of the brief. Actual delivery quality still requires observation.
- Explain the change and choose **Propose promotion or rollback**. Under **Reviewed proposals**, compare versions and record a reason for approval or rejection. To restore a retired version, compare and propose it again. Existing briefs retain their original versions.
- Use **Record observation** on real work. Record acceptance, criteria met, interventions, review minutes and regressions. Leave unknown values blank. Sharing measurements is optional. Notes remain private. A later private observation removes the earlier shared result from assignment selection.

<a id="codex-automation"></a>
## Choose how much authority to give Codex

| Goal | Use | Where to verify |
| --- | --- | --- |
| Discuss a change | **AI Chat → Project** with **Ask before actions** where available | Inspect the response and any proposed action. |
| Prepare board tasks | **Plan with AI → Draft Board Plan**, revise, then **Add Tasks To Board** | Find the resulting Intake cards. |
| Reserve manual pickup | Tell the coordinator “Board only. Leave these tasks unassigned.” | Check ownership and pickup settings on each card. |
| Run one private brief | [Focus](#focus) | Review the retained candidate and its evidence. |
| Continue across eligible cards | [Start Work Loop](#work-intake) for the selected project | Inspect the first claim in **AI Intake** and cross-check **Operations Map**. |

A direct instruction to the coordinator can start work. For a discussion, say so explicitly. For multiple projects, name the projects and dependencies. For example, request the export contract first and allow the client change only after its contract test passes. Check **Actions** and the receipt before repeating a request. Previously granted permissions can include remote publication.

<a id="work-intake"></a>
## Start eligible work in AI Intake

![AI Intake in Agentic Prism Desktop](../assets/screens/ai-intake.png)

*HN-101 is ready on the Board. AI Intake shows why it is waiting. Automatic pickup is off for this project.*

**Before making a card Ready**, check the active project, repository, development settings, agent, outcome and acceptance criteria. A running loop may pick up the card immediately.

1. Open **AI Intake** and expand the project. Compare the ticket, queue position, next action and preflight checks. Older eligible work usually goes first. A waiting Focus task can reserve capacity.
2. Inspect **Workers** and **Capacity**. The scheduler queues jobs and workers execute them. Each project allows one implementation at a time. Other eligible projects can proceed in parallel. **Restore Worker Capacity** can cause pending jobs to start immediately.
3. To pick one eligible task, choose **Confirm & start item** where offered. This stops continuation of that project loop. To keep picking up work, use **Start Work Loop**. If Prism asks you to accept unknown usage for this start, check the connected account first. Other safety checks still apply.
4. Open **Activity** or **Live Trace**. Look for an attempt, model, branch, command output and a recent heartbeat. If the lane is waiting, follow [the blocker](#blocked-work).

<a id="automation"></a>
## Keep planning, pickup and schedules separate

| Control | Effect |
| --- | --- |
| **Automated Planning → Scan & plan** | Controls portfolio scans for one project or all projects. **Run scan now** can still run an eligible project manually. |
| **Work on plans** | Permits new pickups. Save the change and check for a separate operator pause. |
| **Operations Map → Play / Stop** | Starts or pauses future pickup for the selected project. **Stop all** covers enabled loops. |
| **Pause rules for Codex work** | Where available, set limits on release or Needs Input queues, failed tests and risky files. Require criteria or a parent Story. Rules start off and zero removes a numeric limit. |
| **Needs me → Capacity and usage budget** | Set concurrent and daily attempt limits, pending Focus tasks and wait time. Recovery attempts count. Daily limits reset at midnight UTC. These limits count attempts, not tokens or money. |
| **Schedules** | Check project work, the work sweep and agent refresh separately. Confirm the target and timing before **Run** or **Resume**. **Pause Active Schedules** affects only those records. |

**To stop unattended work**, pause future pickup, inspect scheduled activity and check active and queued jobs separately. For an unclaimed job, use **Stop Work And Unlock Card** where available. Confirm its final state in AI Intake. Running work can finish. Check other projects and any independently authorized daily delivery, monitoring and publishing. Review and revoke recurring authority separately. Non-default branch pushes and automatic Test require additional permissions. Stable and production remain human decisions.

<a id="blocked-work"></a>
## Clear a blocker without restarting everything

![Autonomous coding dashboard in Agentic Prism Desktop](../assets/screens/autonomous-coding.png)

*The current instruction is to wait for Codex availability. Review the required connection and scheduled check before retrying.*

Open the notification and read **Active blockage review → Evidence** and **Required outcome**. Check prerequisites, an existing claim or successor, a manual pickup restriction, a required shared brief and the available verifier.

- **Product decision.** Use **Discuss with Codex** or **Save direction**. Record which rows belong in the CSV, then **Approve path and continue** if available.
- **External step.** Complete the sign-in, dependency or physical action first. Choose **Human action done — verify**. The system can still detect an unmet condition.
- **Shared decision.** Under **Feedback hold**, use **Hold project pickup** if the decision affects the whole project. For a narrower hold, choose task-only scope where available, identify dependants, enter the reason and **Save feedback scope**. Children and recorded dependants remain held.
- **Schedule or usage.** Check installation and project rules, open decisions, review backlog, failed scheduled runs and required notification destinations. Check the local Inbox. Refresh usage for the connected account if allowance is the issue.
- **Missing execution capability.** Restore the required verifier or worker. Repeated implementation retries cannot provide an unavailable verification environment.

After resolving the cause, use **Recheck And Continue Loop**. Verify the pickup or read the new waiting reason before acting again.

<a id="implementation"></a>
## Follow an implementation from start to integration

A **SHA** identifies a Git commit. Record the start and candidate SHAs so you can explain exactly which code ran.

| Mode | Starting point | Where the result goes |
| --- | --- | --- |
| Individual delivery | Development in Prism’s managed repository, after comparing local and remote history | Check for import and merge into managed Development. |
| Local system review | The latest valid checkpoint where applicable | Inspect the combined check when the project becomes idle. A newer checkpoint requires a current combined result. |
| Focus | The committed revision previewed in the registered project | A retained candidate for manual Git review. |

The worker prepares an isolated copy, checks dependencies and uses the selected context, criteria and relevant earlier failures. Match the attempt to the ticket and agent. Compare the summary, changed paths, candidate, checks and residual risks. If integration stalls, inspect feedback holds, divergence and the recorded base. Choose **Retry development integration** only after resolving the cause. The registered checkout, remote and Testing may still point to different commits.

<a id="verification"></a>
## Decide what the evidence proves

![Review and Release in Agentic Prism Desktop](../assets/screens/review.png)

*Two cards need attention. One awaits review and one needs input. A card listed here still needs evidence for the proposed change.*

In Focus, open **Test results**. For a release, open **Verification**. Match every required result to the same candidate. Inspect changed paths, secret detection, diff formatting, applicable lint and the actual test output.

| Project or check | Evidence to look for |
| --- | --- |
| Laravel | A recognized PHPUnit configuration and completed required tests. |
| Restricted PHP | A committed verification manifest, lint targets and dependency-free tests. |
| Static site or eligible documentation | HTML, JSON and local assets, or required paths and text. |
| Browser behavior | A recorded execution, the observed result and screenshots. Reading a Playwright source file proves only that it was inspected. |

For a required static browser check, configure the requirement before the attempt and commit 1–12 scenarios with a local page, visible selector and expected text. The static Chromium check is supported on Windows. Eligible Laravel projects can use a configured macOS Docker runner for up to five pending Playwright specs. Other combinations can require separate manual checks. See [Testing and audit](05-quality.md).

Use **Download verification record** where available. Download private Focus diagnostic artifacts within seven days. Imported results and supplemental diagnostics cannot override a failed required check. If the environment changed, **Rerun exact-candidate verification**. If the code changed, obtain evidence for the new revision.

<a id="failed-runs"></a>
## Recover a failed run

1. In **Failure Analysis**, compare **Run Timeline**, exit code, failed checks, branch, changed files and blockers. Identify the last successful step and any preserved candidate before clearing anything.
2. For a stale heartbeat, follow **Review stale lock** to **System Health**. Check worker identity, recent output and any finalization in progress. Let an active finalizer finish.
3. For an outdated preparation blocker, use **Reassess Intake**. After repairing dependencies, choose **Verify recovered runtime**. Review the proof, then **Confirm & start exact item**. Verification alone leaves the task waiting.
4. If Development advanced, choose **Recheck preserved work**. Compare the patch against the new base. Enter the candidate SHA for **Review preserved artifact** before authorizing reuse. **Revoke candidate review** withdraws that approval.
5. For a defect, inspect earlier repairs. The system permits at most two automatic repairs and policy can allow fewer. Narrow the task or supply a decision when the limit is reached. For failed Focus work, revise in a new brief.

Keep the original attempt and compare it with the replacement. Stop if the preserved revision changed or the files cannot be attributed to this task. Deleting its workspace may destroy the only recoverable copy.

<a id="git-history"></a>
## Connect board decisions to Git history

![Release branches in Agentic Prism Desktop](../assets/screens/branches.png)

*The control repository and the operator checkout have separate branch information. Check when each was last observed before acting.*

**Git Management** distinguishes your registered working folder from Prism’s independent managed repository. Inspect the recorded observations and refresh them before decisions.

1. Verify the project’s Development, Testing and Stable mappings. Common names are `dev`, `testing` and `main`. For migration, **Preview branch mapping** and inspect remote commits, open pull requests, protections, workflows and deployment targets. Finish active reviews on their recorded branch. Only **Adopt verified testing mapping** once both histories agree.
2. In **Branch details**, choose **Start branch** to create it from managed Development. **Create on GitHub** also publishes it and may trigger remote workflows. For existing work, use **Git work → Save Git link** with the actual branch or commit.
3. Move the plan to **In progress** once its branch resolves. Record each planned commit in order, with the original SHA, the integrated SHA if it changed after squashing or cherry-picking, and any matching project pull request.
4. Open **Release Overview**. Use **Refresh GitHub branches**, compare ahead and behind counts, **Compare with Stable** and **Refresh mergeability**. Inspect conflicts before choosing **Resolve With AI**. Recovery of the control repository affects only the managed copy.
5. Move to **In review** and inspect the linked diff against each criterion. A reviewer can move the plan to **Ready for testing** once Development contains the implementation. Changing criteria or mappings can reopen review. Use a follow-up once a candidate contains the work.

<a id="release-package"></a>
## Choose exactly what ships

![Release readiness in Agentic Prism Desktop](../assets/screens/readiness.png)

*No release evidence is available. Verify the repository and branches before choosing a candidate for Test.*

Suppose Harbor Notes has an export fix and an unfinished chart redesign. Include the fix alone only if it can ship independently.

1. Open **Team Board → Release selection**. Select plans at **Ready for testing** and their prerequisites. Mark the redesign **Held**, record why and specify the next action. Use **Superseded by plan ID** for replacement work.
2. Choose **Preview selected changes**. Inspect the Stable baseline, candidate commit, resulting file tree, source mappings, omitted plans and changed files. Split inseparable changes, resolve dependency cycles or include a missing prerequisite. Preview again after any change.
3. With review permission, choose **Install this candidate on Testing and verify**. This updates managed Testing. If the review package was interrupted after the branch moved, use **Prepare Release Package** where offered before attempting another merge.
4. In **Review & Release**, match the package version and digest. Inspect **Files**, **Work items**, **Verification** and **Dependencies & risk**. Check the release note for features, fixes, test instructions, known issues and rollback steps.
5. Run **Product Alignment Scan**. Review the user flow, architecture, intent and tests against project objectives. The overall score averages code state and objective alignment. Inspect the Development report for this package.
6. In **Feedback**, record severity, reproduction steps and file or line. **Save and queue refinement** links follow-up work. Open feedback blocks approval. Recheck the fix and replacement package, refresh stale analysis and use **Mark analysis done** when addressed. That action supports archival. Approval comes later.

<a id="test-deployment"></a>
## Deploy the candidate to Test

**Deploy to Test** can publish code and incur hosting charges. Use an environment and data set separated from production.

- **Settings → Hosting Integrations → Add environment.** Choose cPanel, WHM / cPanel reseller, Custom API or AWS with the [AWS Hosting extension](08-growth.md#aws-hosting). Confirm environment, region, account, API location and credential reference. Saving a provider does not establish that the Test runner supports it. Review destinations before **Sync known setup**, which can change multiple records.
- **Deployment targets → Configure Test.** Select the project. Check site, pipeline, HTTPS URL, site key, path, port, runtime, database reference, trigger branch, access, indexing, workflow and environment. Save and inspect the connection.
- **Runner.** Check AWS Hosting and runner support. The built-in Windows runner is limited to predefined shared AWS targets and needs PowerShell, AWS access and transfer tools. The GitHub Actions path requires a verified AWS Test target, matching repository, actor and pinned workflow. SSH access alone cannot prove compatibility.
- **Review & Release → Deploy to Test.** Match the package, checks and alignment report. Confirm the candidate and destination. Compare the reported deployed commit with the requested SHA. For an uncertain result, choose **Check existing run** before redeploying.

**Test Verified** requires matching evidence. A successful workflow alone cannot unlock protected approval. Without a supported target, local review can continue while promotion waits. Automatic Test starts off. Where supported, obtain owner authorization, complete a manual deployment with that target and runner, then opt in under **Autonomous Development Pipeline → Save Automation Policy**. Recheck changed bindings. Local system review requires confirmation.

<a id="production"></a>
## Approve, merge and verify the destination

![Release history in Agentic Prism Desktop](../assets/screens/release-history.png)

*Harbor Notes has no recorded release cycles. Check deployment confirmations when establishing what reached a destination.*

In **Reviews**, check the exact SHA, package digest, successful Test evidence and current Development report. Resolve feedback. Confirm the included plans, dependencies, rollback revision and review permission. Choose **Approve exact review**. In **Approval & merge**, verify the default branch and choose **Merge approved release** to advance managed Stable locally. If the remote default moved, refresh the review first.

**Choose one path for this review.**

| Internal version only | Production deployment |
| --- | --- |
| Verify that Stable and Testing still point to the approved commit. On Team Board check the included cards, enter **Internal release version** and choose **Record internal release**. This archives the review and marks included cards Released. Installer compilation and distribution are separate. | Keep the review active. Skip internal version recording. In **Configure Production**, verify the protected GitHub environment, trigger branch and HTTPS health endpoint. Check **Refresh inventory** and **View YAML**. If required, use **Approve exact link** to confirm the workflow checksum and target. |

For production, verify the project, remote base and approved merged SHA. **Push to Prod** in Releases or **Confirm deploy** in the review dialog pushes the approved commit to the default branch for the configured workflow. Follow **Release history** and leave the review active during verification.

In **Deployment confirmations**, compare **Expected** with **Observed**. The configured response header or JSON field must return the full approved merged SHA. If it is missing, conflicting or stale, inspect the health response before repeating the push. Check the user workflow again. For Harbor Notes, check the CSV against the selected date, station and team. Verify that every page is represented and private notes are absent. **Record delivery evaluation** captures acceptance, rejection, regression and measured effort without changing approval.

---

[← Product planning](02-planning.md) · [Guide home](../README.md) · [All topics](index.md) · [Programming and data →](04-development.md)
