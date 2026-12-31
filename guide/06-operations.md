[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-6)

# Operations, storage and recovery

A **Ready** card can be waiting for a dependency. A working agent can be waiting for a test. An idle project can be healthy. Start with the record closest to the question, then follow the work across the system.

[Find a decision](#global-overview) · [Watch work](#operations-map) · [Workers](#runtime) · [Recovery](#system-health) · [Metrics](#metrics) · [Computer analysis](#storage) · [Backup](#backup) · [Safety](#safety-recovery)

<a id="page-guide"></a>
## Where to look

| I want to… | Start here | Check |
| --- | --- | --- |
| See which projects affect one another | **Global → Overview** | Recorded relationships, open decisions and capacity |
| Understand a delay | **AI Operations Map → Live work** | Current task, last useful progress and worker heartbeat |
| Follow a change from request to delivery | **Build Control** | AI Intake, Development, Quality, Review & Release |
| Find a decision behind a result | **Teams → AI Context** and **Memory** | Project, source document, role and most recent handoff |
| Diagnose an interrupted run | **System Health** and **Logs & History** | Incident, owner, lock, attempt and revision |
| Find a slow step | **Loop Performance** | Time in each stage and availability of evidence |
| Explain disk use | **Operations → Runtime → Storage** | The drive measured, scope, scan date and excluded files |
| Understand a control | **? → Open in Documentation** | Page guide, Action guide and Status language for that screen |

In the Control Panel, use `/docs` with a topic such as *recovery*. The Documentation reader can also search inside the articles. A link may open the workspace chooser if no project is selected. Verify the project name again before taking action.

<a id="global-overview"></a>
## Find a decision across projects

![Global overview in Agentic Prism Desktop](../assets/screens/global-overview.png)

*Choose a project, work queue, quality check or release view from Global. Use the project view to inspect a single checkout.*

1. Open **Global → Overview**. Look at **Registered projects** and follow arrows in **Recorded project relationships**. An absent relationship can mean nobody recorded it.
2. Open **All decisions and capacity**. In **Notifications → Action required**, read **What happened** and **Recommended action**. Follow the link to the original task, Focus review or release.
3. For a delay, expand **Global implementation capacity**. Compare active work with free slots, starts today in UTC, waiting Focus submissions and their deadlines. Check whether a repair attempt consumed another slot before resubmitting a task.
4. If you manage this installation, review **Capacity and usage budget**. Check the scope before using **Save limits** to adjust concurrent attempts, daily starts, pending Focus submissions per project or maximum wait. Work already running can continue.
5. In **Product Map**, check the project milestones, delivery stages and recent activity. Compare the affected goal and open tasks with the release status in **Build Control → Review & Release**.
6. Return to the item that requested a decision. Confirm its new state there, then choose **Resolve notice** for that report. This acknowledges the notice. The original task can still be open, and another failure can raise another notice. Check **Recent updates** for the next outcome.

For example, the Harbor Notes CSV export might be delayed because a shared data service changed. Follow the dependency to its owner before raising the limit for every project.

<a id="operations-map"></a>
## Follow an implementation in the AI Operations Map

**Ready work** identifies candidate tickets. **Live work → Workspace details** distinguishes all Ready cards from those eligible for pickup. A parent Story groups work. Its individual Story Items can enter AI Intake.

![AI Operations Map in Agentic Prism Desktop](../assets/screens/map.png)

*Follow an individual ticket across its stages. The waiting labels distinguish queued work from an active attempt.*

1. Locate the export ticket. In **Build Control → AI Intake**, read the first unmet condition. Check the project setup, owner hold, dependency, connected Codex account and usage allowance.
2. Use **Review development settings** if prompted. Verify the model, task limit and repair limit. Choose **Play** for Harbor Notes. **Start all** applies across eligible queues and skips empty or ineligible projects. Each project runs one implementation at a time.
3. Watch **Current task**, attempt number, elapsed time and **Useful progress**. A heartbeat establishes that a process checked in. Compare the time with its latest file, test or other activity.
4. Use **Delivery flow** to follow the task through Quality to review. Match the candidate revision with the attached checks. Planning activity has its own **Scan queue**.
5. To pause future pickups, choose **Stop** on the project or **Stop all** for the portfolio. Queued work can still start and active work can finish. For eligible unclaimed queued work, open the card and review **Stop Work And Unlock Card**.

Recheck the loop and the card after any control change. Several attempts in Recent outcomes can all belong to one ticket. A project can be ready for review without being approved for release.

<a id="runtime"></a>
## Check the scheduler and workers

![Runtime Manager in Agentic Prism Desktop](../assets/screens/runtime.png)

*The scheduler and background services have separate states. Read the status of each service before using a recovery control.*

The scheduler checks what is due. A queue holds a request until a worker can run it. Chat, planning and implementation can rely on different workers.

- **Read the machine state.** Check the time, CPU, memory, disk and Codex status in the Mac menu bar, Windows notification area or supported Linux tray. Closing a window may leave a runner active.
- **Compare expected and observed state.** Open **Operations → Runtime → Runtime Manager → Check health now**. Compare the saved state, observed runner and heartbeat, queued jobs, active runs and worker counts.
- **Repair the missing part.** Verify local ownership if asked. Use **Start background runner** or **Restore missing workers**. **Reconcile runtime** can restore both. Check waiting jobs first because restoring a worker can immediately start queued work.
- **Check the tools.** In **Runtime → Commands**, choose **Codex Version**, **Codex Help**, **Codex Exec Help** or **GitHub Auth Status**. Read **History**. For missing choices, use **Settings → Refresh Codex options** and confirm the account in use.
- **Pause scheduling.** Use **Pause loop → Confirm pause**, then **Finish pause** if requested. Check outstanding work separately. When ready, choose the offered **Resume loop**, **Start loop** or **Check & start**. Verify the new event under **Recent continuity events** and inspect the original ticket.

The default scheduler checks board sync and autonomy every minute, review work every five minutes and health every ten minutes. Portfolio planning and deep technical review default to 02:15 and 03:30 in the planning time zone. Deep technical review also depends on [automatic scans](02-planning.md#planning-scans) being enabled. A missing permission, worker or prerequisite can defer the action.

**Check shared boards separately when pausing.** The scheduled [Server sync](07-collaboration.md#sync-tasks) has its own check outside the autonomy loop. Review [project selection](07-collaboration.md#sync-selection) to pause selection-based transfers.

<a id="system-health"></a>
## Recover an interrupted run once

A lane reserves a project's implementation slot. A lock records its owner. Releasing a lock while the old process is active risks two writers changing the same work.

| Observation | Next step |
| --- | --- |
| Several projects stopped together | Compare **System Health** with **Global view → Detailed Reports**. Check readiness, capacity, account, tools and allowance. |
| A single attempt stopped reporting | Use **Inspect failure**. In **Logs & History**, filter by project, date and status. Compare the recorded process, heartbeat, latest test and **Current lane controls**. |
| The change exists but a check did not run | Preserve the candidate. Verify the repaired runtime, inspect the receipt and authorize one continuation when offered. |
| Another device or process may own the task | Use **Pause Lane** while investigating. Check the owning device and wait for finalization. |
| The process has definitely ended | Follow the incident's recovery action. Use **Release Lock** only after verifying the former owner stopped. **Mark Recovered** records your inspection. Check the ticket separately. |

**Refresh Heartbeat** is for a confirmed live owner. Releasing a lock never terminates a process. For an eligible fresh attempt use **Retry Via Intake**, review any archive or cleanup confirmation and check for a single new queue entry. Keep earlier attempts for comparison.

If repeated failures point to instructions, inspect **Prompt Improvement Suggestions → Create Proposal**. Compare the captured text and proposed change. **Export Review** lets someone inspect it. **Reject** leaves the proposed addition out. **Approve** changes the target instructions and can affect later runs.

<a id="metrics"></a>
## Read analytics without double counting

![Project analytics in Agentic Prism Desktop](../assets/screens/analytics.png)

*The decision queue identifies HN-107. Compare the open work by owner, status and priority before assigning more.*

- **Delivery Metrics** separates the current queue from work completed during a period. Check status, owner and priority. Updating an old card can move its last-edited date without recording another completion.
- **System Health → Loop Performance** lets you filter by window, project, resolved model and stage. Choose **Apply → Inspect** on the task. Compare queue, execution, verification, recovery and waiting time. Overlapping intervals count once. Check requested model, resolved invocation, provider confirmation, reasoning settings and token coverage. Grades need at least five verified results. Narrow the date range if the sample reached its limit.
- **Detailed Reports** includes KPI trends, metric definitions, missing sources and proposed repairs. A blank signal needs investigation before interpreting a trend.
- **Global overview → Git analytics** uses a UTC range. Select a project, decide whether to **Include likely bots**, then **Apply range** and choose a repository or author. If history is shallow or stale, fetch in Git and choose **Check sources again**. The all-project view counts a non-merge hash once. Repository totals can overlap and cherry-picks create new hashes. Aliases can represent one author. Renames, generated files, binaries and blank lines can contribute zero lines.

One verified export after two failed attempts can mean three runs, one completed task and several commits. Measure whether the exported data is right. Lines changed and tokens spent cannot answer that question.

<a id="maintainer"></a>
## Trace a problem with maintainer tools

**System Map** connects planning, workers, workspaces, memory, checks and release controls. Authorized maintainers can also open **Dev Dashboard**. Search and zoom **Architecture** to trace the affected flow, separating current behavior from proposed changes. Use **Laravel Pulse** to match a slow action to requests, queries and queue delays at the same time. Compare visual issues against **System UI**. Where included, the owner's **Navigation Map** can show available links by audience and page. Confirm the route in the correct signed-in account.

In **Runtime**, **Refresh Team Registry** restores missing local starter cards and chats. **Refresh Agent Roles & Context** updates standard assignments and backs up managed instructions before rewriting them. Neither performs Server sync.

A local administrator can use **Maintainer access** after a person signs in locally with GitHub. Verify their sign-in email, choose **Grant access** and check the list. Use **Revoke access** when the role ends. A development build or a plan preview confers no extra permission.

<a id="project-context"></a>
## Find the instructions behind a project

![AI Files Index in Agentic Prism Desktop](../assets/screens/ai-context.png)

*Filter the index by project and file type to find instructions and reports. Private context is inspected through its own storage view.*

Open **Projects** to verify the registered folder. In **Storage → Context & scans → Project-owned context**, confirm where this installation reads instructions. Older folder-only projects may still use an earlier location.

| Source | What belongs there |
| --- | --- |
| `agentic-prism/context/product.md` | Durable goals, users and constraints |
| `agentic-prism/context/backlog.md` | Background for longer-term work |
| `agentic-prism/context/roles/` | Role-specific instructions |
| Team Board | Current assignments, ownership, changes and task history |
| `agentic-prism/private/` | Locally generated private memory |

Filter **Teams** and **AI Context** by project and type. Protected files can be absent from ordinary search. Compare Purpose, the card and the latest handoff. The next prompt can change even when the committed code has stayed the same.

For a move, use **Verify project context folder** or **Relocate verified context** where available. Review relocation receipts and recovery paths. Preserve both versions if there is a conflict. Leave folders owned by another installation intact. If a folder is exposed by a web server, serve only public output, block access to the full Prism project folder and verify that protection before retrying.

Keep context and private memory out of Git. Review deliberately shared material, such as saved queries and shared scan summaries, separately. Exclude the entire `agentic-prism` directory from application deployment packages and inspect the finished package.

<a id="memory"></a>
## Correct a preference or preserve a project lesson

1. In **Prism → Memory**, enter a preference and choose **Remember**. For example, “Lead with blocked projects in my morning summary.” After a call, check the exact wording and source.
2. Use **Edit → Save correction** or **Forget**. **Save identity** pins a custom description. Forgetting a note leaves conversations and earlier exports intact. Deleting a call can remove dependent notes and prompt exports while retaining work already created from it.
3. **Turn memory off** pauses recall and learning for new requests. Turning it back on starts a fresh recent-chat window. **Reset memory** clears the custom description, notes and follow-ups while retaining the permanent ID.
4. Use **Teams → Memory** for a handoff. Confirm the decision against the board. In **Storage → Maintenance → Reviewed project knowledge capsules**, select the objective and **Compile draft**. Separate exact evidence links from suggested associations.
5. Choose **Mark reviewed** and then **Accept capsule** for the current version. If evidence changed, compile and review a new version. Acceptance supersedes the earlier version. Checks, release approval and cleanup each require their own evidence.

<a id="storage"></a>
## Understand disk use, performance and project security

![Computer performance in Agentic Prism Desktop](../assets/screens/performance.png)

*The CPU, memory and Prism drive panels show a point in time. Collect more readings before attributing slow work to a resource limit.*

Open **Operations → Runtime → Storage**. Opening this page starts no drive or project scan. Those scans require the local desktop owner. Remote and forwarded browser sessions cannot inspect their reports.

### Drives

1. Connect the drives you want to examine. Choose **Refresh drives**. The first list selects supported local drives. Review the selection before choosing **Scan selected drives**. A removable SSD can appear as local when the connection type is unknown.
2. Leave the screen if needed, then return to check progress or cancel. The scanner walks accessible local file names and sizes without reading file contents. Network shares, virtual filesystems, links and special files are excluded. Operating system permissions still apply.
3. Compare drive capacity, top-level groups and **Show largest developer folders**. A nested dependency directory already contributes to the measured total. A disconnected drive or denied folder can cause partial coverage.

Capacity comes from the operating system. Logical bytes can count several hard links to the same data. Snapshots, sparse files, shared APFS capacity and live changes can affect comparisons. A large folder or cache name tells you where to investigate, without guaranteeing recoverable space.

### Performance

Compare CPU, RAM and disk during a build and after it finishes. Graphs use up to 24 samples from the last five minutes of this browser session. Look for sustained load rather than judging a single spike. The disk gauge covers the volume hosting the Prism runtime. Use **Drives** for a separate build destination.

### Project security

Select the registered project and choose **Scan project**. Built-in checks examine names for disguises and selected scripts and package manifests up to 1 MiB for suspicious patterns. They do not execute project code. Legitimate installers can raise findings and real threats can go undetected.

For an additional pass, install ClamAV independently and update its official definitions. Refresh the scanner and choose **Include ClamAV antivirus**. The integration checks standard install locations and requires definitions no more than seven days old. Review its status and detection count separately. Reports display up to 50 findings, with antivirus detections first.

Review flagged files with dedicated security software before running code. A partial, skipped or failed check cannot establish safety. These tools provide no continuous monitoring, quarantine or remediation. See **Account → Terms of use**.

Drive and project scans keep the latest report of each type in an encrypted local file cache for up to 24 hours after the last update. A report can contain names, relative locations and findings. **Clear report** leaves the original files in place. The scans run locally without uploading files, contacting AI or fetching signatures.

### Storage inventory and maintenance

- **Scan Prism & Codex** prepares a separate inventory. Check its time and completeness. Compare **Overview** with **Storage inventory** for execution workspaces, Codex history, database records and generated files.
- Under **Context & scans**, choose **Preview compact context**. Check included sources, selected board items, omissions and Purpose revision. Rebuild if Purpose changed. **Maintain derived context** can save a selection and refresh it during later scans. Scheduling remains separate.
- **Build protected context index** helps identify identical content. Two projects may intentionally have identical instructions. Preserve private context, history, active workspaces, backups and recovery evidence.
- Open **Review cleanup** or **Maintenance → Safe cleanup**. For a **Safe to clear** category, inspect **Exact generated locations** and what will remain. Type the displayed confirmation phrase and choose **Clear safely**. Start over if the preview expired or files changed. Scan again to measure the result.

<a id="backup"></a>
## Move a team to another computer

![Team backup in Agentic Prism Desktop](../assets/screens/team-backup.png)

*Create an encrypted backup on the source device. Verify the file on the destination before beginning a restore.*

Use **Storage Analytics → Team backup** while signed in as the local owner. Keep the original installation until you have checked the copy. Move repositories, saved project files and uncommitted changes separately.

1. Let active work settle. End calls and review sensitive notes. Choose a unique passphrase with at least 16 characters, enter it twice and choose **Download encrypted backup**.
2. Store the `.prism` archive outside repositories and public folders. Store the passphrase separately. Prism cannot recover a lost passphrase. Choose **Verify only**, then compare date and counts.
3. On the destination use a fresh, updated profile with the same GitHub account or the same email for a local-only account. Before creating projects, verify the same trusted archive again. Existing teams or other users block restoration.
4. Within ten minutes, re-enter the passphrase, confirm the archive and select **Restore team**. Repeat verification if the window closes. Restore does not merge profiles.
5. In **Projects → Update location**, relink each checkout, verify its original repository and reconnect accounts. Compare cards, agents, chats and notes. Review interrupted calls, unfinished work and skills before enabling automation.
6. In **Recovered project notes**, inspect each note. For eligible owner-only projects, confirm **Use for project learning** where appropriate. Notes start disabled. Disable recall or choose **Forget note** as needed.

| Included where available | Transfer or authorize separately |
| --- | --- |
| Stored identities, custom specialists, team roles, skills, local board cards and events, eligible project and account conversations, saved transcripts and recognized notes | Source files, account credentials, sessions, Server records, private Focus and editor chats, audio, deployment settings, workspaces, queues, automation grants and approvals |

Allow up to 2 MiB per recognized Markdown file, 48 MiB before compression and 32 MiB after encryption. The destination upload limit can be smaller. A team archive is one part of recovery. [Server recovery](07-collaboration.md#server-recovery) has its own checkpoint process.

<a id="action-guide"></a>
## What a click authorizes

| Action family | How to use it |
| --- | --- |
| Read only | Check details, preview the selected evidence and confirm you have the right project. |
| Local change or process | Saving can change local state immediately. Running a tool can start a worker or invoke project code. |
| Confirmation | Read the target, changes, preserved data and recovery options before confirming. |
| Human gate | Review the precise scope and evidence before authorizing a protected action. |

A busy indicator belongs to that request. Leave the draft intact and check its outcome if the request times out. A retry limit can specify when to try again.

<a id="data-sharing"></a>
## Check the destination before sharing

| Action | What to inspect |
| --- | --- |
| Hosted AI, voice, images and research | Connected provider, prompt, attachments, project evidence, conversation excerpts, questions and websites visited. Image requests use a separate connection. |
| Git, package checks and workflows | Account, repository, branch and remote actions. Project registration can write repository metadata. Dependency services may receive package names and versions. |
| Device pairing | Project names and columns, board grants, existing ticket titles and previous scan findings. Review these before either operator selects a project. |
| Market, CV and leaderboard | Document data, chosen audience, optional sync and statistics. Each has a separate sharing decision. |
| Network Effect | Brand, destination, wording, moderation rights and recurring campaign scope. Publishing can be public. |
| Build, terminal, SQL, browser tests and deployment | Host, credentials, database and environment. A connection named Test can still point at production. |

Inspect comments, literal values and filenames in exported documents, screenshots, saved queries, scans and backups. Redact personal and customer details, keys, device invitations and conversation text before sharing.

<a id="safety-recovery"></a>
## Know when to stop

Configured autonomous work can inspect scoped context, plan, implement, test, repair, create branches and make local commits. Where configured it can integrate verified candidates into controlled development work and stage a release branch. Preserve existing edits, active checkouts and project knowledge.

Keep exact release approval, default-branch integration, production deployment, credential or billing changes and production data under explicit human control. Customer contact and spending require the applicable authorization. Revisit unresolved product decisions with the owner. Focus publication and implementation require separate authority.

Read the reason on the item, compare the live evidence, choose the smallest repair and confirm what continued or stayed on hold. If a remote action timed out, check the external receipt before repeating it.

<a id="common-questions"></a>
## Answers to common questions

**Why did the task remain open after I resolved a notice?** The notice records your acknowledgment. Follow the linked ticket and inspect its remaining condition.

**Why did work start after I stopped a project?** An earlier request can already be queued. Inspect the active worker and its attempt before changing the lock.

**Why is my colleague missing my project instructions after cloning?** The checkout, local private context, Desktop database and Server records have different scopes. Verify project context and transfer eligible team knowledge deliberately.

**Why does the same file appear in two storage views?** Drive totals, workspace inventories and developer-folder breakdowns can include the same bytes. Compare their scopes before adding values.

<a id="check-evidence"></a>
## Verify an outcome or report a problem

For the Harbor Notes export, a useful record follows the request through the ticket, exact candidate revision, check results, package and observed CSV on the intended destination. Check which columns were present and whether private observations stayed out.

- Record app version, channel, operating system, role and project. For a shared project include the Server version and device selection.
- Note the starting screen, minimal steps using sample data, expected outcome, observed outcome and time.
- Compare the plan revision, card, attempt, changed files, commit and check results. Distinguish passed, failed, skipped and unrun checks. Record any setup failure separately.
- Match the selected package and destination with the deployment receipt. Check the external result directly. Release records can precede deployment.
- Include a relevant topic link and a redacted screenshot if helpful. Identify the last confirmed step and the next unanswered question.

---

[← Testing and System Audit](05-quality.md) · [Guide home](../README.md) · [All topics](index.md) · [Linked computers and shared boards →](07-collaboration.md)
