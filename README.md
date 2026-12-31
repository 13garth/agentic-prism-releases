<p align="center">
  <a href="README.md"><img src="assets/navigation/home-active.svg" alt="Overview (current page)" width="224"></a>
  <a href="releases/desktop/README.md"><img src="assets/navigation/desktop.svg" alt="Agentic Prism" width="224"></a>
  <a href="releases/server/README.md"><img src="assets/navigation/server.svg" alt="Agentic Prism Server" width="224"></a>
  <br>
  <a href="releases/plugin/README.md"><img src="assets/navigation/plugin.svg" alt="Agentic Prism Plugin" width="224"></a>
  <a href="guide/developer-market/README.md"><img src="assets/navigation/developer.svg" alt="The Developer Market" width="224"></a>
  <a href="guide/extension-market/README.md"><img src="assets/navigation/extension.svg" alt="The Extension Market" width="224"></a>
</p>

![Overview — Five connected tools for software teams.](assets/banners/home.svg)

<a id="agentic-prism"></a>
# Agentic Prism · Guides and support

[Explore the illustrated guide](guide/index.md) · [Check release availability](releases/README.md) · [Open a support issue](#support) · [Search all issues](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue)

Agentic Prism connects the work you do in a local repository with the people and tools you choose to bring into it. You can start with an idea in Codex, develop it in Desktop, coordinate a second computer through Server, find a tool on The Extension Market or share your experience on The Developer Market.

> [!IMPORTANT]
> **Both Markets are available on the web.** Desktop, Server and the free Codex plugin are in preview. There are no public installers here. GitHub’s **Code → Download ZIP** contains guides, images and support forms.

## How the five applications work together

Imagine a research team needs a field journal. The team wants to export observations without sharing private notes. Here’s where each application fits.

| Application | What you can do | What connects it to the others |
| --- | --- | --- |
| [Agentic Prism](releases/desktop/README.md) | Open the journal repository, plan a CSV export on the Board, edit the code and run the checks. | Desktop holds the local checkout and test evidence. You choose which services to connect. |
| [Agentic Prism Server](releases/server/README.md) | Let another computer see who reserved the export task and compare project scans. | Server coordinates linked boards and findings. Share source changes through Git. |
| [Agentic Prism Plugin for Codex](releases/plugin/README.md) | Draft the export requirements in chat, then look up the ticket from Codex. | Connect a project folder to work with its Board using your existing permissions. |
| [The Developer Market](guide/developer-market/README.md) | Prepare a CV, find a collaborator or respond to an interview invitation. | Review skills from your local Git history in Desktop. Sync a private summary and choose what appears on your profile. |
| [The Extension Market](guide/extension-market/README.md) | Discover a field note viewer or publish a tool for other teams. | Review a package in Desktop before activating it. A catalog listing alone never runs a tool in your project. |

You can use Desktop on one computer without Server. Both Markets also work independently in a browser. [See how the Markets connect to Desktop](guide/08-growth.md#connected-markets).

## Product releases

See the [release directory](releases/README.md) for Desktop, Server and plugin availability. For announcements, choose **Watch → Custom → Releases** at the top of this repository. All three share a [GitHub Releases feed](https://github.com/13garth/agentic-prism-releases/releases).

## Market support

Both Markets are available on the web. Choose a support page for troubleshooting, privacy requests and GitHub issue forms.

| Website | What you can do | Help | LinkedIn |
| --- | --- | --- | --- |
| [The Developer Market](https://thedevelopermarket.com/) | Create a CV, [review Git skills and Codex stats privately](guide/developer-market/README.md#private-snapshots), share an [Open to Work poster](guide/developer-market/README.md#open-to-work) or arrange interviews. | [Developer Market support](guide/developer-market/README.md) | [The Developer Market](https://www.linkedin.com/showcase/146337963) |
| [The Extension Market](https://theextensionmarket.com/) | Browse the catalog, [review a package in Desktop](guide/08-growth.md#install-web-extension) or [publish a versioned extension](guide/extension-market/README.md#publish). | [Extension Market support](guide/extension-market/README.md) | [The Extension Market](https://www.linkedin.com/showcase/147147883) |

Follow [Agentic Prism on LinkedIn](https://www.linkedin.com/company/147164120) for project news.

## Which parts do I need?

### I work on one computer

Start with **Desktop**. [Register a folder](guide/01-start.md#register-project), [describe the purpose of the project](guide/02-planning.md#about-purpose) and add a task with a clear way to check the result. Desktop can work on its own. You decide when to involve a coding agent, which files it sees and which actions you approve.

[![Harbor Notes Board showing seven tickets at different stages, including an export task ready for work](assets/screens/board.png)](guide/03-delivery.md#team-board)

*The [Team Board](guide/03-delivery.md#team-board) for Harbor Notes, a fictional field journal. Open a card to follow the request, work attempts and review history.*

### I use more than one computer

Add **Server** when you want two devices to agree on which tasks are available. If one computer reserves a ticket, the other can see that reservation after sync. Each computer keeps its own checkout and tools. Use Git to share the code and compare the exact revision before testing.

[Set up Server](guide/07-collaboration.md#server-setup) · [Pair a device](guide/07-collaboration.md#pair-devices) · [Choose what syncs](guide/07-collaboration.md#sync-selection) · [Recover a connection](guide/07-collaboration.md#server-recovery)

### I want to start in Codex

The **Agentic Prism** plugin gives Codex two skills. **Kickoff** turns an idea or a local folder into a draft purpose and first task. **Operate** helps you check existing work and carry out approved actions in Prism. A first request can be as simple as this.

> Help me plan a field journal for a coastal survey team. Draft a one-paragraph purpose and one task I can test. Leave the project and Board unchanged.

You can plan before connecting a Board. If you have preview access and want to work with project data, follow the [standalone Codex connection guide](guide/01-start.md#standalone-codex). Access follows your existing Prism permissions. Codex usage limits and costs for other services you choose still apply.

### I want to find people or tools

Use [The Developer Market](guide/developer-market/README.md) to review a profile, create a CV or arrange an interview. A private profile draft and a public profile have different audiences. [Check sharing choices](guide/developer-market/README.md#private-snapshots) before publishing.

Use [The Extension Market](guide/extension-market/README.md) to find a package or share one you built. Check its publisher and version before [reviewing the package in Desktop](guide/08-growth.md#install-web-extension).

## Follow the field journal example

A researcher selects **North team, Harbor Point, 4 May**. The field journal should export two sightings from two pages. Instead, it exports the whole season. Where did the filter go missing?

1. [Draft the investigation](guide/01-start.md#codex-workflow). Ask Codex to trace how the export selects its rows. Keep this first pass read-only.
2. [Write a testable ticket](guide/03-delivery.md#team-board). Include the two expected sightings, the empty result and what someone outside the team should see.
3. [Inspect the code](guide/04-development.md#editor) and [compare the source rows](guide/04-development.md#sql-editor). A formatter can produce a valid file from the wrong records.
4. [Test the result](guide/05-quality.md#browser-tests). Check the exported file, both pages of results and the access rules.
5. [Review the evidence](guide/03-delivery.md#verification). Match the change to the tested revision before deciding whether it belongs in a release.

[![The Harbor Notes test workspace showing three passing Playwright checks](assets/screens/test-results.png)](guide/05-quality.md#browser-tests)

*Three Playwright checks passed. Do they cover everything the ticket asks for? The [illustrated walkthrough](guide/walkthrough.md) shows what the checks prove and what still needs testing.*

<a id="support"></a>
## Questions, bugs and suggestions

Use the [shared issue tracker](https://github.com/13garth/agentic-prism-releases/issues) for Desktop, Server, the Codex plugin, the Agentic Prism website and both Markets. Search for the problem first. If you find the same behavior, add any new information to the existing thread.

Choose the system where the problem appeared. Each form applies the system label and a question, bug or enhancement label. For a cross-system problem, include the last successful step and the first failing step. Select a system name to browse its issues.

| System label | Covers | Create an issue |
| --- | --- | --- |
| [Agentic Prism](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue%20label%3A%22Agentic%20Prism%22) | Desktop, Codex plugin or Prism website | [Ask for help](https://github.com/13garth/agentic-prism-releases/issues/new?template=01-ask-for-help.yml) · [Report a bug](https://github.com/13garth/agentic-prism-releases/issues/new?template=02-report-a-bug.yml) · [Suggest a feature](https://github.com/13garth/agentic-prism-releases/issues/new?template=03-feature-request.yml) |
| [Agentic Prism Server](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue%20label%3A%22Agentic%20Prism%20Server%22) | Server setup, device pairing or shared boards | [Ask for help](https://github.com/13garth/agentic-prism-releases/issues/new?template=04-server-ask-for-help.yml) · [Report a bug](https://github.com/13garth/agentic-prism-releases/issues/new?template=05-server-report-a-bug.yml) · [Suggest a feature](https://github.com/13garth/agentic-prism-releases/issues/new?template=06-server-feature-request.yml) |
| [The Developer Market](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue%20label%3A%22The%20Developer%20Market%22) | Profiles, CVs, recruiter access or interviews | [Ask for help](https://github.com/13garth/agentic-prism-releases/issues/new?template=07-developer-market-ask-for-help.yml) · [Report a bug](https://github.com/13garth/agentic-prism-releases/issues/new?template=08-developer-market-report-a-bug.yml) · [Suggest a feature](https://github.com/13garth/agentic-prism-releases/issues/new?template=09-developer-market-feature-request.yml) |
| [The Extension Market](https://github.com/13garth/agentic-prism-releases/issues?q=is%3Aissue%20label%3A%22The%20Extension%20Market%22) | Catalog, package compatibility or publishing | [Ask for help](https://github.com/13garth/agentic-prism-releases/issues/new?template=10-extension-market-ask-for-help.yml) · [Report a bug](https://github.com/13garth/agentic-prism-releases/issues/new?template=11-extension-market-report-a-bug.yml) · [Suggest a feature](https://github.com/13garth/agentic-prism-releases/issues/new?template=12-extension-market-feature-request.yml) |

### What to include

| Affected area | Useful information to include |
| --- | --- |
| **Agentic Prism Desktop** | Operating system, app version, screen name and the smallest safe steps that show the problem. |
| **Agentic Prism Server** | Desktop and Server versions, the type of sync and whether one or several devices are affected. |
| **Codex plugin** | Codex client, plugin version if known and whether the problem occurred during setup, planning or Board access. |
| **Website** | Public page, device type, browser and what happened when you followed a link or used a control. |
| [**The Developer Market**](guide/developer-market/README.md) | Developer or recruiter view, page name, browser and the step where you got stuck. |
| [**The Extension Market**](guide/extension-market/README.md) | Catalog or creator view, browser and the step where the result differed from what you expected. |

**Issues and attachments are public.** Use made-up data and summarize errors in your own words. Leave out personal or customer information, screenshots, logs, source files, paths, credentials, connection details and private links. Keep sensitive security or account matters out of public issues. You need a GitHub account to post. There is no guaranteed response time.

## Choose a guide

| I want to… | Read | Useful starting points |
| --- | --- | --- |
| Get started and work with AI | [1 · Desktop and Codex](guide/01-start.md) | [First session](guide/01-start.md#first-session) · [Control Panel](guide/01-start.md#control-panel) · [Chat choices](guide/01-start.md#choose-chat) · [Prism and voice](guide/01-start.md#coordinator) |
| Define what the product should do | [2 · Product planning](guide/02-planning.md) | [Purpose](guide/02-planning.md#about-purpose) · [Scans](guide/02-planning.md#planning-scans) · [Business decisions](guide/02-planning.md#business-decisions) · [Move to Board](guide/02-planning.md#plan-transfer) |
| Run a team and ship a change | [3 · Delivery](guide/03-delivery.md) | [Agents](guide/03-delivery.md#agents) · [AI Intake](guide/03-delivery.md#work-intake) · [Automation](guide/03-delivery.md#automation) · [Git](guide/03-delivery.md#git-history) |
| Work on the software itself | [4 · Development](guide/04-development.md) | [Editor](guide/04-development.md#editor) · [Debugging](guide/04-development.md#debugger) · [Local sites](guide/04-development.md#local-sites) · [Database](guide/04-development.md#database-connections) · [Browser](guide/04-development.md#browser) |
| Prove the result and investigate risks | [5 · Testing and System Audit](guide/05-quality.md) | [Browser journeys](guide/05-quality.md#browser-tests) · [Test data](guide/05-quality.md#test-data) · [Screenshots](guide/05-quality.md#screenshots) · [Licenses](guide/05-quality.md#licenses) |
| See what is running or recover work | [6 · Operations](guide/06-operations.md) | [AI Operations Map](guide/06-operations.md#operations-map) · [Runtime](guide/06-operations.md#runtime) · [Storage](guide/06-operations.md#storage) · [Backup](guide/06-operations.md#backup) |
| Coordinate more than one computer | [7 · Agentic Prism Server](guide/07-collaboration.md) | [Pairing](guide/07-collaboration.md#pair-devices) · [Permissions](guide/07-collaboration.md#server-teams) · [Shared tasks](guide/07-collaboration.md#sync-tasks) · [Recovery](guide/07-collaboration.md#server-recovery) |
| Reach users or extend Prism | [8 · Community, profiles and extensions](guide/08-growth.md) | [Network Effect](guide/08-growth.md#network-strategy) · [CVs](guide/08-growth.md#cv-documents) · [Developer Market](guide/08-growth.md#marketplace) · [Extensions](guide/08-growth.md#extensions) · [Pricing preview](guide/08-growth.md#pricing) |

**Looking for a particular screen?** Browse the [screen directory](guide/screens.md) or [full topic index](guide/index.md). In Desktop, open the [Control Panel](guide/01-start.md#control-panel) with **Control + K** on macOS or **Alt + K** on Windows. Try `/docs backup` to find the backup instructions.

## About this guide

The [screen directory](guide/screens.md) shows the default dark theme in the 31 December 2026 development interface. We captured the app in an isolated browser session on Windows. The project, team, tickets and survey records are fictional. Features depend on the build, operating system, connected services and permissions. If you already have a preview, check [requirements](guide/01-start.md#requirements), [updates](guide/01-start.md#desktop-updates) and the [diagnostic checklist](guide/06-operations.md#check-evidence).

Agentic Prism is proprietary. Third-party components and starter projects retain their own licenses. Pricing and supporter details in the guide are previews.

[Website](https://agenticprism.online/) · [Support](https://agenticprism.online/support.html) · [Plugin privacy](https://agenticprism.online/privacy.html) · [Back to top](#agentic-prism)
