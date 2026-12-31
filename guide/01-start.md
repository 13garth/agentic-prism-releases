[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-1)

# Desktop and Codex

<a id="work-with-codex"></a>
## Ship a small change with Codex and Agentic Prism

Suppose **Harbor Notes** helps a coastal research team record observations in the field. A researcher filters the journal to one day and chooses **Export filtered sightings to CSV**. The download contains the whole season. How do you find the cause, fix it and prove that only the right sightings leave the app?

Use Codex to read the relevant code, suggest a test and implement the agreed change. Use Agentic Prism to keep the request, permissions, Git revision, work ticket and test evidence together. The example below uses fictional data. Apply the steps to a checkout you can change safely.

![Desktop documentation in Agentic Prism Desktop](../assets/screens/desktop-guide.png)

*The opening Codex guide in the signed-in reader. Search across the guide or use Copy topic link to return to a specific article.*

| I want to… | Start here |
| --- | --- |
| Open my first workspace | [Sign in](#first-session) · [Add a project](#register-project) · [Connect Codex](#codex-connection) |
| Work from the Codex app I already use | [Connect standalone Codex](#standalone-codex) |
| Turn one question into working code | [Walk through the export](#codex-workflow) · [Verify the result](#codex-quality) |
| Find a setting, a task or the right assistant | [Control Panel](#control-panel) · [Settings](#workspace-settings) · [Conversation guide](#choose-chat) |
| Delegate more work | [Coordinator](#coordinator) · [Calls](#voice-calls) · [Automatic check-ins](#monitoring) |
| Plan a larger change before coding | [Define the outcome and review a plan](02-planning.md#about-purpose) |

<a id="codex-workflow"></a>
### Turn one code question into one attempt

#### 1. Find the smallest useful piece of evidence

Select Harbor Notes. Check the project root and the [verified repository](#project-setup). In **Programming**, open and save the export handler or its nearest test. In the footer, open **AI Chat**, choose **Project** and check the project name again.

Open **Context** → **Use current file path** → **Saved file content** → **Preview context**. Read the actual preview. Exclude secrets, customer records and unrelated changes. Tick **Include this preview in my next chat message** and return to **Chat**. An open editor tab alone supplies no file contents to this conversation.

Under **Action approval**, choose **Ask before actions**. Try this first question.

> Discussion only. In this snapshot, find where the export gets its date range and limits sightings to the selected station and authorized team. Compare that with the list view if you can. Identify the smallest regression test and tell me which file you need to see next. Wait before making changes.

![Draft review request in Agentic Prism Desktop](../assets/screens/prompt.png)

*The project pane keeps the export function in view. This question is still a draft, with Ask before actions selected.*

Check the cited lines yourself. If Codex can see only a call to a shared query, provide that query in a new preview. A missing filter in the first file could be applied elsewhere. Ask for the shortest reproducible example before spending a run on a fix.

#### 2. Make the expected result testable

On the completed answer choose **Create coding task**. Review the copied question and answer. Restore any missing detail and remove anything private. With **Read only**, open **Coding tasks** and write the description manually. Choose **Create private task**.

In **Brief**, save a short outcome and a few checks another developer can repeat. Here is a suitable example.

> **Outcome** — A researcher can export all sightings matching the selected date, station and team, even when the list spans multiple pages.
>
> **Fixture** — At Harbor Point (station 7), the North team has sightings N1 and N2 on 4 May and N3 on 5 May. The South team has S1 on 4 May. Use a page size of one.
>
> **Acceptance checks** — North filters to 4 May and gets N1 and N2 exactly once. An empty date produces only the existing CSV header. A North user requesting South’s export is denied. Keep private notes and exact coordinates out of the CSV. Preserve column names, order and the list’s definition of a day. Leave unrelated reporting screens alone.
>
> **Evidence** — Reproduce the broken date filter first. Add a regression test, rerun it after the fix and report the exact command, result and any skipped checks.

Use **Discuss** or **Plan** while refining the brief. Neither starts implementation. A saved task is still private at this stage.

#### 3. Decide who will change the files

- **Managed attempt in Prism.** Finish or isolate any concurrent edits. In **Implementation** choose **Preview starting revision**. Verify the project, committed base, destination and text the team will see. If the base lacks a needed change, resolve that first. Unsaved buffers and uncommitted changes do not become part of this base. Tick the authorization and choose **Start implementation**. This publishes the saved brief to the Board and requests one isolated attempt. The private conversation stays separate.
- **Direct edit in standalone Codex.** Open the correct working copy separately, check the branch and existing edits, and give Codex the same brief. Keep the corresponding card in Intake and avoid a second writer. Request a diff and the exact checks that ran. [See how the local connection works](#standalone-codex).

For managed work, record the ticket number. If it waits, inspect the waiting reason, project permission, worker, account allowance and available capacity before sending the same request again. **Cancel waiting task** is available before a worker claims it. Once claimed, follow the active attempt on the Board.

<a id="codex-quality"></a>
### Check what the change actually proves

Match **ticket → attempt → candidate revision** before trusting a result. In **Verified candidate changes**, inspect the diff for unexpected files, weakened checks and altered access rules. In **Verification evidence**, look for the test command, its outcome and the revision it ran against. A test can exist in the diff yet never have run.

Ask for an independent read of the diff and the evidence you supply.

> Review only. For each acceptance check, identify the supporting test and its result on this revision. Flag missing evidence, unexpected changes to permissions and any path that still exports another team’s notes. Recommend the smallest additional check.

Choose **Preview local review branch**. Confirm the candidate and proposed branch, then **Create local review branch**. Use that branch for your own checks. Verify the revision again before running the relevant suite and downloading the sample CSV. Inspect the file itself, including the header and every row. If you record a private observation, leave unknown measurements blank. Recording a result does not approve or integrate the change.

| Target | Repeatable check to add |
| --- | --- |
| Web app | Exercise the filter with keyboard and mouse. Reload, download and inspect the file at narrow and wide widths. |
| API or service | Send authorized, empty and denied requests. Record status, headers and returned rows. |
| Desktop or mobile | Test the save dialog on the intended platform. Cancel, reopen and retry. Check where the file lands. |
| Library or command-line tool | Run a small consumer against the changed build. Check output format, compatibility and failure handling. |

If the candidate changes, check the new diff and rerun affected tests. If the check failed or never ran, keep the criterion open. Document the smallest failing case so the next attempt can address it.

<a id="system-flow"></a>
### Follow the work through delivery

| Decision | What to verify before moving on |
| --- | --- |
| Is the request clear? | The brief describes a user outcome, boundaries and a repeatable check. For larger work, review [the plan and prerequisites](02-planning.md#product-plan). |
| Can implementation start? | Check the named project, assigned role, dependencies, revision and authority. A private implementation request and automatic Board pickup are different ways to begin work. |
| Did the change pass? | Read the attempt, verification results and review decisions. Check whether the candidate actually reached Development. |
| What will ship? | Inspect the release package, included tickets and exact revision. Other eligible changes may be present. Verify the target environment before a Test deployment. |
| Is it safe to proceed? | Compare Test behavior with the acceptance checks. Review release readiness and the separate human Production decision. Confirm the deployed revision at the destination. |
| Did it help? | Repeat the user action against safe sample data. If a midnight note is missing, record the date range, time zone and revision in a follow-up. |

**Gradually increase automation.** Start with discussion, then one reviewed attempt. When repeated work is predictable, review the next eligible Ready card, supported tests, capacity, schedule and review settings before enabling **Work on plans** or using **Play**. **Stop** prevents further pickup. Inspect separately any work already running. A planning scan, an implementation, a release package and a deployment each have their own status.

<a id="start-here"></a>
## Set up Desktop and find your way around

Desktop opens a local workspace on the computer that has your files. Background workers handle queued operations. The scheduler starts timed work. You can edit locally without connecting a Server. A linked Server adds shared workflows with their own permissions.

| Area | Go here to… |
| --- | --- |
| **Global** | Switch projects, see portfolio activity and configure shared services. |
| **Project Management** | Review direction, planning, people and Board work. |
| **Programming** | Open files, compare changes and work with private coding tasks. |
| **Testing** | Configure and run checks, then read the results. |
| **Database** | Select the intended connection and inspect data. |
| **Browser** | Inspect a site or gather research. |
| **System Audit** | Investigate findings in the local project. |

Use the **?** beside a control for help without leaving the screen. **Open in Documentation** opens that exact topic in the signed-in reader. Use **Copy topic link** to share a reference such as `/help#standalone-codex` without sharing your project or local address. Paste the reference into Documentation search on another installation. Open **Bookmarks & notes** to save an article with a private note. The reader also searches article text. Control Panel **/docs** finds topics by title, summary and curated terms.

<a id="first-session"></a>
### Sign in for the first time

![GitHub sign-in in Agentic Prism Desktop](../assets/screens/sign-in.png)

*Desktop identifies the user through GitHub. Connect Codex separately when you are ready to use hosted AI.*

1. Open the intended Desktop edition. Choose **Sign in with GitHub** using an account with a verified primary email. Approve access to your identity and email. If prompted for device sign-in, enter the displayed code on GitHub, authorize the app and return. Choose **Check authorization** if needed. Start over if the code expired.
2. Open **Settings** → **Global settings** → **Workspace settings** → **Configure projects folder**. Select the parent directory containing your checkouts. Verify **Current folder**.
3. In **Control Panel** → **Projects**, select a project or [add one](#register-project). Open **Programming** and find a file you recognize. Check the root before editing.
4. For hosted AI, [verify the ChatGPT account](#codex-connection). Check [Runtime Manager](06-operations.md#runtime) before relying on background work. If the Codex sign-in expires, local editing remains available. Reconnect Codex before requesting hosted work again.

**A missing action can have several causes.** GitHub sign-in identifies you. GitHub CLI credentials govern repository operations. The project roster governs team access. Reviewer, operator, Server, deployment and external service access can differ. The saved local runner owner can retain control even with reviewer access off. Without a saved runner, a sole local account can qualify as owner. Check which GitHub account registered the project as well.

<a id="desktop-updates"></a>
### Check a build or update Desktop

In the account menu, record the edition and version and read **Build notes and what to test**. Dev, Testing and the main edition keep separate profiles. If a project appears to be missing, check the edition, account and project path first.

1. Save files and drafts. Pause new pickup and let important work finish. Back up the project repositories and the local profile separately. Keep the profile database and its encryption settings together and private.
2. On an enrolled installation use **Check for updates** when offered. For a manually supplied build, verify the platform, edition and channel. Allow a normal exit and let any migration finish.
3. Reopen the same edition. Confirm the build number, project locations, connected account, **System Health** and interrupted tasks. Retest the affected workflow before resuming automation. A linked Server has its own update process.

If startup fails, preserve the profile, note the exact error without sensitive data and use the offered recovery tools or a verified backup. Updating Desktop leaves repository updates to their own Git workflows.

<a id="requirements"></a>
### Plan for your machine

Check the build supplied for your operating system and processor. Windows x64 uses WebView2. macOS uses Electron on Intel or Apple silicon. Ubuntu x64 is a development environment. Feature availability varies by build and platform.

For routine work, budget **16 GB of RAM and 20 GB of spare SSD space beyond your project files**. For several builds, large worktrees or heavier tests, start around **32 GB and 50 GB or more**. Local models have their own requirements. Leave at least 10% of the drive free for temporary work and updates. Check [Storage Analytics](06-operations.md#storage) weekly. Use the drive monitor for headroom, the storage map for details and **Review cleanup** to inspect what would be removed.

<a id="control-panel"></a>
### Find the right project, record or tool

![Control Panel search in Agentic Prism Desktop](../assets/screens/search.png)

*Searching for `/boards export` finds HN-101 by its title. The result is a board card, so you can go directly to the work.*

In **Projects**, check the framework, color and **Current** marker. Star frequently used projects. Open **Manage projects** for the full path. In **Search**, enter a ticket, branch or phrase. Press Down to reach matches and Up to return. Open the full search for categories and further pages.

| Search | Useful when… |
| --- | --- |
| `/project Harbor`, `/workspace` | You need the right project or workspace. |
| `/boards export`, `/planning`, `/architecture`, `/agents` | You need the task, plan, recommendation or team member. |
| `/tests CSV`, `/analysis timeout` | You need a test or finding. |
| `/ide export` | You know part of a filename. Select at least one project. Use Programming to search file contents. |
| `/tools`, `/history`, `/docs`, `/info`, `/faq` | You need a tool, past activity, documentation, a definition or a quick answer. |

Filter to as many as 50 projects. Narrow the set if the result limit gets in the way. Under **Tools & status**, reset filters and check access if an entry is missing. In **Logs & History**, select one or all projects, then filter test, activity or recovery records. Check the project before opening or downloading a record. The public **About** page describes Prism. A project’s **About** describes that project.

<a id="workspace-settings"></a>
### Change the right settings

| Scope | Examples |
| --- | --- |
| **Personal settings** | **Appearance**, **Language & navigation**, **Browser**, **IDE code editor**, **Voice & audio**, **Account & sharing** and eligible Codex options. Turning off **Remember active section tabs** clears tab choices in this browser. |
| **Project settings** | Project Management for team and direction, Testing and Database for their setup, Programming for eligible deployment settings. Check the selected project first. |
| **Global settings** | Projects folder, Server, hosting, AI runtime and memory limits. Changes can affect everyone using this installation. Changing the folder leaves existing registrations at their original paths. |

Choose **Grid** or **Table** in each supported directory. For a connected profile, inspect **View sync** and resolve conflicts before **Retry sync**.

<a id="personal-links"></a>
### Organize your sidebars

Use **Quick Links** for shared shortcuts. Choose **+** on either sidebar, select one or several destinations and choose **Save**. To add a website, choose **Add external link**. Enter a full HTTP or HTTPS address without credentials. Choose **Agentic Prism Browser** or **System Browser**, then set the name, icon and color. Select **Apply to all** before **Add shortcut** to append it to the same sidebar in every layout. A matching shortcut in another layout moves to the end and keeps its appearance. Later edits affect only the current layout.

To pin the page you are viewing, open **My links** in the top navigation, choose **Use current page**, check the name and URL or Prism path and select **Save shortcut**. Drag or use the arrows to reorder. These shortcuts belong to your account on this device.

For a personal list, open **My links** on the right. Choose **New section** and use **Icon grid** for frequent tools or **Menu rows** for longer names. You can mix and reorder sections. Pick destinations, select **Add to section** and choose **Save**. Each layout remembers its own list. Extensions keeps the same list while you switch between package details and running tools. Unavailable links can return when the project or active package changes.

For example, put the Board and Testing in a grid above a menu of project references. To switch between registered repositories, use the sidebar project selector. **Project Connections → Create Project Link** groups two or more projects. Removing the link leaves the projects and their files intact. Configure [test services](05-quality.md#browser-tests) separately.

For Quick Links, drag shortcuts between bars, or right-click or press **Shift+F10** to edit or remove one. Each layout holds 40. If another tab saved first, check the refreshed order before repeating the edit. Project shortcuts follow the selected project.

English and Dutch are bundled. Other languages use the translation service. Appearance includes color-vision options. In a narrow window use **Files** or **Project** and **Navigation** to open drawers. Escape closes one. See **Keyboard shortcuts** for the full list.

| Action | Windows | macOS |
| --- | --- | --- |
| Control Panel | Alt+K | Control+K |
| AI Chat | Ctrl+Alt+A | Command+Control+A |
| Find files | Ctrl+Shift+F | Command+Shift+F |
| Toggle left or right sidebar | Alt+[ or Alt+] | Control+[ or Control+] |

<a id="register-project"></a>
## Bring a project into Prism

In **Control Panel** → **Projects** → **Add project**, check the projects folder first. Choose the source that matches what you already have.

![Add Project in Agentic Prism Desktop](../assets/screens/add-project.png)

*Existing Folder lists eligible repositories under the selected root. Harbor Notes is already registered, so the picker labels it Already added.*

| Source | Steps and consequences |
| --- | --- |
| **Existing Folder** | Select the project root and review **Inferred setup**, commands and risks. Toggle additional folders with Control-click on Windows or Command-click on Mac. Shift-click selects a range. Choose **Add project**. Each root gets its own registration. Retry only failures. Registration runs local inspection. Requests for a draft brief or backlog go into initial setup, without starting an AI scan. |
| **GitHub** | Paste the github.com repository URL. Confirm local Git access, owner and destination. Use **Branch override** if necessary, then **Clone and Add**. Leave **Local URL** empty where offered to skip hosting. |
| **Starter Templates** | Check the requirements and license. **Laravel Scaffold** starts with authentication and roles. **Artisan CMS Scaffold** adds pages, menus, media, SEO and mail. **HushDeck** provides local HTTPS previews and per-site reviewer permissions. Check the catalog in your build. **Download starter package** gives you the archive. To register a project, supply its name and an unused directory, then **Create project from template**. |
| **More Types** | **Add Design Project** creates a brief with an optional local Figma reference for handoff. Use a fresh folder because this can replace `design-brief.md`. **Add Mermaid Project** needs a unique filename. Open the resulting `.mmd` file to edit and preview the diagram. |

Check **Manage projects** → **Info** for the root, framework, purpose and setup. A clone or new project can queue About analysis and an eligible first planning scan. Inspect those records before requesting more work.

<a id="project-catalog"></a>
### Pick up a repository on another computer

**Profile projects** shares repository identities via a private GitHub catalog. Uncommitted edits, your Desktop profile and live Board history stay separate.

![Project registry in Agentic Prism Desktop](../assets/screens/projects.png)

*Only Harbor Notes is registered on this device. A catalog can help locate repositories when setting up a new machine.*

1. On the first device, sign in to Prism and GitHub CLI with the same account. Under **Manage projects** → **Profile projects**, choose **Create private catalog on GitHub** once or **Connect existing catalog**. The `agentic-prism-catalog` repository must be private, personally owned and independent of a fork.
2. Choose **Sync registered projects**. For missing entries, check origin and GitHub access. Confirm the commits you need are available on GitHub.
3. On the second device, use the same account and configure its projects folder. Choose **Connect existing catalog** → **Check for updates**. Refresh a list older than 24 hours. In **Available to fetch**, verify the owner and choose **Fetch to this device**. Prism can reuse a matching checkout or reconnect a missing registration.
4. Verify the branch, commit and team access. New registrations begin with team chat, About awaiting approval and automatic scans and pickup off.

For visible, non-private projects, open **Workspace settings** → **Compare Windows and Mac**. Copy the Windows snapshot, paste it on Mac and choose **Compare with this checkout**. Inspect unpublished commits, local edits and Server mappings. **Unknown** means evidence is missing. This comparison transfers no files and performs no merge.

<a id="project-groups"></a>
### Switch, hide, reconnect or remove

- **Switch between related projects.** In **Project Connections** choose **Create Project Link**, select 2–25 projects and confirm a name. **Open project** marks the link **Active**. Switch between members one at a time. A project can appear in several links. Edit membership and **Save changes**, or remove the link to drop the grouping and shortcuts. Links provide navigation only. Permissions and Git state remain unchanged.
- **Reduce clutter.** In **Manage projects**, choose **Hide on this device**. Restore through **View hidden** → **Unhide on this device**.
- **Recover a moved checkout.** Choose **Update location**, select the new path under the projects root and choose **Save Location And Rescan**. Verify setup, About and the original Board.
- **Delete a local registration.** Wait for active attempts to finish. Choose **Remove**, read the path and counts, type the project name and confirm **Remove From Agentic Prism**. This can cancel planning and deletes local agents, conversations, tasks and schedules. The checkout, managed Git files and remote repository remain. Re-registering cannot restore that local history.

<a id="project-setup"></a>
### Prepare the Board, team and tests

![Project configuration in Agentic Prism Desktop](../assets/screens/project-configuration.png)

*Local preview, automation and delivery destinations need separate setup. This example has no deployment target.*

1. Compare the inferred package manager and commands in **Info** with the project instructions. In **Team Board** → **GitHub repository**, enter the actual owner and repository. Choose **Connect and verify**. **Create private repository** creates a new remote. For an empty repository, publish the intended first commit and verify again. Check the CLI account and origin if they disagree.
2. Look for **Verified** and the repository ID. The Desktop owner can select registered accounts in **Project Management** and choose **Save project team**. For an organization, enter the organization and team slug. Choose **Preview GitHub members**, inspect matches and **Connect matching members** within ten minutes. Existing assignments are preserved. Repeat the preview when membership changes. Manage shared Board rights on Server.
3. Use **Project team setup** to create or repair starter AI roles. Check **Configuration** for the local preview and runtime. Install intended dependencies and run the expected checks in **Testing**. Unsupported verification can hold automatic work.
4. Under **Global** → **Plan with AI**, inspect **Awaiting setup**. Choose **Resolve setup** and, after checking repository identity, **Confirm setup recovery**. Prism can restore missing references in its isolated copy while preserving working files. Recheck planning, deferred Intake and the default branch before delivery.

<a id="codex-connection"></a>
## Connect Codex and choose the right conversation

![Codex connection in Agentic Prism Desktop](../assets/screens/codex-connection.png)

*Check an existing sign-in, connect an account or look up the standalone Codex setup. This profile has no provider linked.*

Open the ChatGPT status card in **Control Panel** or **Global settings** → **Codex connection**. Choose **Verify existing Codex sign-in** if the local CLI is signed in. Otherwise use **Sign in with ChatGPT**, complete the browser step and return. Verify **Connected**, account identity and remaining usage separately. Never put a sign-in code or token in a prompt.

In **Configuration** → **Project team and development runtime**, check roles before **Check models and save development defaults**. Model, concurrency and repair defaults affect all projects on this installation. Test with the [read-only question](#codex-workflow). If connectivity drops, verify the existing account again. On Windows, check runtime diagnostics for a missing Codex execution host.

<a id="live-team"></a>
### Ask a project team for advice

Open **Live Team** and check the project above the conversation. If the roster is empty, choose **Set up starter team** or use **Add agent**. Open an agent’s profile to check its role and **Decisions & limits** before addressing it.

Ask Prism a question or type `@` to choose an agent. For example, ask “Which test would show that an export respects the selected station?” To bring in another perspective, choose **Ask a specialist**, pick the specialty and send the question. Look for the consultation result in the conversation before crediting a specialist with a review.

Switch projects to open a different room. If the project can no longer be verified, reload and confirm the registration before continuing. Use the [Team Board](03-delivery.md#team-board) to assign work and check execution evidence separately.

<a id="standalone-codex"></a>
### Work from the standalone Codex app

1. In Desktop, open **Connect Codex** → **Standalone Codex** → **Prepare folder**. Open the displayed folder as a local project in Codex and start a local chat. Leave Desktop running. The supplied instructions use `curl` to contact the local service. Keep the private connection file out of Git and prompts.
2. Ask Codex to list accessible projects. Match the exact project slug and use it in later requests. Check Purpose and current Board records first.
3. If you have write access, ask for one Intake item and check its ticket and title under **Planned** or the Board’s Intake location. Shared Boards also require Server permission. Before editing a card, ask Codex to reread the ticket and revision. It can update title, priority, summary, acceptance criteria or next action. If the record changed, reread it. Stop or finish running work before editing.

> List my accessible Prism projects. Locate Harbor Notes and confirm its slug. Read the current Purpose and export tickets. Suggest one missing test. Do not change files or Board records.

> Create one Intake item for the missing date-filter test in the confirmed project. Include the sample data, expected rows and an empty result. Return its ticket. Leave implementation for my review.

The prepared folder connects to records. Authorize the real checkout separately for file edits. An Intake card could become eligible for pickup later. Check visibility and registration if a project is missing. **Refresh folder** updates a changed local address. **Disconnect folder** revokes the connection while leaving earlier changes intact.

<a id="choose-chat"></a>
### Who sees the answer and what can happen?

| Conversation | Context and effect |
| --- | --- |
| **Global Chat** in the account menu or **Global** in AI Chat | Personal conversation and supplied references. Requires your hosted account even with Ollama. No project, command or web access. |
| **Programming** → **AI Chat** → **Project** | Private code discussion using supplied snapshots. Review a proposed edit before saving. Use **Coding tasks** to prepare a private brief. |
| Project **Plan with AI** | Team-visible investigation with Codex Lead. Review and add a draft to the Board when ready. |
| **Browser Research** | Current public sources using a supported hosted connection. Open and inspect the cited pages. |
| **Prism Text** or **Voice** | Decisions across projects. Direct requests can start work. Say “discussion only” for advice. |

**Global Chat** stores replies in **Private chat history**, separately from earlier portfolio history. Restate older details when needed. A request includes up to 12 completed exchanges within 48,000 bytes. Only one turn can run. Choose **Cancel queued message** while waiting. After five minutes of running, **Release expired request** frees the slot and discards late answers. The earlier process may still finish.

<a id="models"></a>
### Choose the model and where it runs

![Local model settings in Agentic Prism Desktop](../assets/screens/local-models.png)

*Review the selected inference method and check the local runtime and device before downloading model files.*

- **Hosted defaults.** Verify Codex, then **Refresh Codex options** in Settings. Under **Model & Reasoning**, check the shared default and separate choices for planning, implementation, quality, release review and chat. For one message use **Chat model**, **Reasoning level** and **Response speed**. Standard, Fast and Ultra fast depend on access and model support.
- **Coordinator.** In Prism **Model settings**, set **Text** and **Planning and check-ins** separately, then **Save Prism models**. Check **Last request by channel** and **Usage today**. Project workers have separate usage.
- **Local inference.** Start Ollama and open **Settings → Local models → Check local runtime**. Check memory, storage, license and tool support before downloading. Under **Try a local prompt**, choose a downloaded model and **Run locally**. This sends only the example text and leaves your defaults unchanged.
- **Device configuration.** In **Codex configuration**, individual Settings changes save automatically. **Edit TOML** requires **Save**. If the file changed elsewhere use **Reload file** and reconcile your changes. Prism can override session defaults.

### Choose where each stage runs

Let active and queued work finish. Select **Installation defaults** or a specific project first. A project marked **Custom** has its own choices. Use **Inherit** to return it to the installation defaults.

| Mode | What happens |
| --- | --- |
| **Codex** | Hosted Codex handles the work. This is the default. Some protected projects only offer this mode. |
| **Offline** | Eligible AI stages use verified local models. If a required model is unavailable the stage stops. Restore the model or explicitly change the routing. |
| **Hybrid** | Choose a model per work loop stage. **Codex for reviews** offers a starting point. Hosted steps can receive project context, earlier local output and shared discussion history. |

Check **What runs where** and choose **Save for this project** or **Save defaults**. Saving approves the installed model versions. Recheck and save after model weights change. In [Live Team](#live-team), each speaker’s choice must fit the project mode.

Local inference preserves project permissions and checks. Git and deployment connections can remain active. Global Chat, voice and [automated planning scans](02-planning.md#planning-scans) need hosted access.

<a id="project-chat"></a>
### Turn a team discussion into proposals

In the project’s **Plan with AI**, check the project in the message box. Create starter roles if Codex Lead is missing. Open **Add context or choose team members**. Leave **Question context** on **Auto detect** or choose a focus such as **QA / risk**. Advisers contribute to the lead’s answer.

Attach up to five snapshots, 2 MiB each and 6 MiB total. UTF-8 text and source are limited to 16,000 bytes each and 32,000 combined. PNG, JPEG and WebP need image support and at most 16 megapixels each. Review the content before sending. Both **Read only** and **Ask before actions** prevent file editing and command execution in this chat.

Follow **Status**. For a stalled queue, check the **Project Chat** worker in **Codex Runtime**. Under **Evidence & source references**, compare **Context supplied to Codex** with **Evidence cited in this answer**. Verify old references against the current files.

Choose **Draft Board Plan**. Check scope, child tasks and acceptance criteria, then **Discard Draft** or **Add Tasks To Board**. Match new titles under **Planned**. Intake means review is pending. **Clear Chat** hides messages. Durable context such as compacted summaries can remain.

<a id="specialists"></a>
### Get a second opinion

![Specialist library in Agentic Prism Desktop](../assets/screens/specialists.png)

*Compare specialists by role and category before adding one to a project.*

In **Specialist library**, filter by **Area** or **Search expertise**. Inspect **Method and definition** and **Download consultation brief** for the version reviewed. **Add specialist** lets you define when to consult, which method and evidence to use and what to deliver. Exclude project and customer details from definitions added to the shared library.

In project chat, open **Specialist decisions & limits**. Manual requests are the default. Choose **Off** or **Also let agents ask when uncertain** as needed and decide whether a second field is allowed. Under **Add context or choose team members** → **Independent review**, select **Ask a specialist**. The question must stand alone within 800 characters. The specialist receives neither attachments nor the conversation.

> A journal export accepts a date range and a team identifier. Membership may change after the list loads. Which check should run at download time, and what test would demonstrate it?

Review the separate advice, uncertainty, proposed check and decision. Verify the recommendation against the actual change. Each specialist consumes a call, including failures. The project limit defaults to six per day, adjustable from 1 to 20, and resets at midnight UTC. **Save limits** stops active consultations. **Off** also blocks reuse. **Forget consultation** removes the question, advice and decisions while retaining usage, chat and Board records.

<a id="coordinator"></a>
## Delegate to Prism, the personal coordinator

The local owner can ask Prism to explain, draft or implement work across projects. **Direct requests can start work with monitoring off.** Before using Text or Voice, review project names and selection in **Autonomy Configs**, agents and skills in **System map**, and decisions in **Memory**. Correct stale decisions. Turning memory off stops recall and learning. **Reset memory** clears identity, notes and follow-ups while retaining conversations.

![Prism coordinator in Agentic Prism Desktop](../assets/screens/coordinator.png)

*Monitoring is off. Voice, text, morning check-in, memory and model settings are available from the same workspace.*

| Desired outcome | Try saying |
| --- | --- |
| Advice | “Discussion only. Which tests would catch an export that ignores the active date range?” |
| Independent proposals | “Board only. Add one unassigned Intake card for CSV date coverage and one for keyboard access to the export menu. Leave both for manual review.” |
| Dependent work | “Draft only. First verify the journal API’s date rules. Once those checks pass, reuse them in the Harbor Notes export. Wait for me before starting.” |

For a draft, open **Plans**. Check each of the 1–12 tasks for project, scope, agent, acceptance criteria and prerequisites. Resolve ambiguous names, roster changes and conflicting cards before **Start local work**. Each verified local project needs owner control, planning, pickup, local system review and a working scheduler. Clear an explicit stop before dispatch. One dispatch can proceed without ongoing Play.

Follow **Active** and **History**. Independent projects can run together. Dependent tasks wait for evidence. Match tasks to Board tickets and attempts. A successful checkpoint still needs a check for Development integration. Use **Leave feedback** for later planning, **Stop plan** to interrupt work or **Retry task** after correcting a failure. For uncertain submissions choose **Recheck and continue** before requesting another plan. **Forget plan** removes an inactive plan. Review any associated cards and Git changes separately.

<a id="coordinator-actions"></a>
### Check what an action can change

Open **Actions** to request an operation or follow one from chat. Choose the project by name and number. Start with a status check for workload, Board activity, quality or delivery. Use the system check for scheduler and connection problems.

| Request | Before you send it |
| --- | --- |
| Refresh About, run a technical scan or run configured tests | These can queue immediately. About consumes model allowance. The technical scan skips a fresh deep dependency audit. Tests execute project code. |
| Change project automation or prepare a local release | Check planning, pickup and the schedule. Shared Boards are excluded. Local preparation can include every eligible Development card. Use selective release controls for a subset. |
| Push Development or Release | Check origin, branch and commit. Existing authority can allow an immediate remote push. |
| Create a private GitHub repository | Verify account and name before **Approve once**. Creation includes a README. |
| Deploy to Test | For a single workflow, choose **Review release**, inspect the package and destination and choose **Confirm this Test deployment**. Cloud charges can apply. |

Review pending repository and Test requests within **15 minutes**. Check **Requests and recent results**, use **Cancel** when available and follow the recorded job or workflow to its destination. Verify the resulting revision before retrying an uncertain operation.

**Automate future verified pushes** allows recurring publication. Recurring delivery depends on monitoring, planning and current project authority. **Turn off automatic delivery** revokes future follow-ups. A completed push remains published and an external service may already have accepted work.

<a id="voice-calls"></a>
### Speak to Prism and review the transcript

1. Connect hosted Codex, allow microphone access and check input and playback in **Voice settings**. Choose an available voice, model, reasoning level and reply preferences for the next call.
2. In **Prism Voice**, choose **Call** for a personal cross-project conversation. For one project, select it and choose **Start a new Codex voice chat**. Project calls require team access. You can ask to open a page, inspect recent work or schedule a Board task once or repeatedly. State the time zone. Eligible owners can start, stop or retry local plans in that project.
3. For incoming decisions, start monitoring and enable **Allow incoming calls** in **Calls**. Choose **Test ring**. Keep Prism open to **Answer** or **Decline**. After a missed call, choose **Call back** or **Dismiss** to resume alerts.
4. Use **Mute** to speak privately. **Hang up** or close the call window. Check **Plans** and **Actions** for resulting work.
5. In **Manage transcripts**, find a personal call. Check for missing words or transcription errors and follow any existing plan link. Under **Review a project task**, correct the project, summary and tests before **Start local work**. For a draft, use **Generate implementation prompt in Text**.

**Save Prism calls** starts enabled. Switching it off stops capture. Enabling it again applies to new calls. Prism saves no audio. Project calls stay outside this personal history. Deleting a transcript also removes linked memories and exported prompts. Previously shared work remains.

<a id="morning-briefing"></a>
### See what changed overnight

In **Calls** → **Morning schedule & quiet hours**, or through **Autonomy Configs**, choose **Call if available, otherwise text**, **Text only** or **Off**. Set the time zone, a start and later end time, and **Weekdays only** if needed. Avoid overlap with quiet hours, which silence all incoming calls and morning notices. Equal quiet times disable silence. Choose **Save morning schedule**.

For automatic invitations, enable monitoring and focus the app during the window. Voice also needs incoming calls enabled. For a manual review use **Morning check-in** in Voice or **Read morning briefing** in Text.

Check **Since** and **As of**, then **System & capacity** and each project. Expand transitions, delegated work, failed checks and requests for input. The open count can stay level when one task finishes and another reopens. **Ask about this briefing** attaches the comparison to your next question. The first briefing establishes a snapshot. Choose **Mark as read** after reviewing it to set the next comparison point. Use **Read briefing** after a failed or missed call and **Refresh briefing** if the comparison could not be saved.

<a id="ai-clipboard"></a>
### Reuse a prompt, command or image

Ask in Text or Voice for a format and destination, for example “Send a plain-text checklist for testing the Harbor Notes export to AI Clipboard.” You can also say “Save your last reply to AI Clipboard.” Ordinary replies and check-ins need an explicit request.

Open the receipt or **AI Clipboard** tab. Review full commands, targets, arguments and placeholders. If sensitive values block delivery, request placeholders. **Copy** replaces your system clipboard. Paste into an editor to verify. **Save** downloads UTF-8 text or PNG. Use manual selection or Save when copying is unavailable. Prism never executes a clipboard command.

The encrypted local collection keeps the latest 20 items. Save important items early. **Reload item** retries the preview. **Remove** deletes that delivery and leaves the conversation intact.

Image generation requires a separately configured, billed Images API and is unavailable in local mode. Describe the entire subject in one request. Previous chat and project details are excluded. Before repeating an interrupted request, check usage and worker status. Prism does not automatically retry it.

<a id="monitoring"></a>
### Start with status checks, then allow new work

Monitoring starts off. **Plan new work** starts selected. Check both settings before enabling a schedule.

1. Choose **Check now** for analysis without task creation. Read **Activity** and **Needs attention**. Resolve account, capacity and scheduler issues.
2. In **Autonomy Configs** → **Check-ins**, choose continuous monitoring or an interval of 1, 3, 6, 12 or 24 hours. The default is six hours. Continuous monitoring responds to new evidence and follow-ups.
3. Under **Plan new work**, choose **No, check status only** for observation. If enabled, planning can add cards to eligible idle Boards using project direction, findings, failed checks and saved research. Reusing saved research performs no live search.
4. Review **Projects for automatic work**. Selection also limits delegation from Text and Voice. An empty selection prevents idle tasks while allowing you to name a project directly.
5. Choose **Save settings** → **Start monitoring**. Verify **Last check**, **Next check** and **Activity**. Review new cards before changing pickup settings.

Prism can add up to two idle tasks daily, including at most one eligible Network Effect experiment. Scheduled calls pause for the day after four calls, 40,000 combined coordinator and Network Effect tokens, $2 in reported charges or unknown token usage. Thresholds are checked before the next scheduled call. Actual spending can exceed them.

**Stop monitoring** leaves direct requests, delegated tasks, project workers, portfolio scans and campaigns to manage separately.

<a id="improvement-trials"></a>
### Trial a regression test or documentation change

Continuous improvement starts off and has its own project selection. A useful trial might add a test after two independent export failures, or document a missing architecture decision.

1. Enable the local scheduler, monitoring, planning, local system review and the project work loop. In **Autonomy Configs** → **Continuous improvement**, choose verified local repositories with independent control checkouts. Shared Boards are ineligible.
2. Set **Tasks per day** from 1 to 10 and **Tasks awaiting results at once** from 1 to 3. Both default to one. Choose **Enable improvements**. Save this tab separately from Check-ins.
3. Check **Last check** and **Plans and skill history**. Every five minutes Prism can examine the latest scan and up to 50 failed checkpoints from the previous 30 days. Busy Boards wait.
4. Inspect the candidate. A trial can add one new test or document and one versioned list of permitted steps. Existing files are excluded from edits. Match the independent local result to the task and revision before relying on it.

Up to two active skills can guide later implementations. A later failure can trigger rollback. **Roll back** restores an eligible earlier version and preserves Git history and checkpoints. **Pause improvements** suspends new work, acceptance and skill use. **Stop** targets a running trial. **Retire** takes one version out of use. **Forget skill** removes saved guidance and proof links.

---

[Guide home](../README.md) · [All topics](index.md) · [Product planning →](02-planning.md)
