[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-4)

# Programming, data and local development

To check the **Harbor Notes** CSV export, follow a field sighting from the database, through the export code, to a file downloaded in Browser. Compare the CSV with every page matching the date, station and team filters. Exclude private notes. Start with a trusted checkout, a test database and fictional records. Programming can write to your actual project folder. Before editing, check the project name, folder and branch independently of any [automated task](03-delivery.md#implementation).

| I need to… | Go to |
| --- | --- |
| Locate an export function and change it | [Explorer](#editor) · [Code navigation](#code-navigation) · [Conflicting edits](#editor-recovery) |
| Run a local check | [Terminal](#terminal) · [Debug](#debugger) · [Run and build](#run-build) · [Containers and custom commands](#docker-custom) |
| Preview a site or test an email | [Sites](#local-sites) · [Mail](#local-mail) · [Packages](#packages) |
| Understand the data | [Connections](#database-connections) · [SQL](#sql-editor) · [Diagrams](#schema-diagrams) · [Shared queries](#project-files) |
| Check what a visitor sees | [Browser](#browser) · [Developer tools](#web-inspector) · [Research](#web-research) |

<a id="editor"></a>
## Find, compare and edit files in Programming

![Programming workspace in Agentic Prism Desktop](../assets/screens/editor.png)

*The editor shows export.js. Check the selected fields and the team, station, date and visibility filters before testing the CSV.*

1. Open **Programming**, expand **Project files** in **Explorer** and look for Git badges on changed folders. Use **Refresh search** if another tool created files recently.
2. Search for text such as `exportSightings`. Use **Show search details** to include or exclude paths. To find a filename instead, leave the text blank and enter a pattern such as `*Export*.php` in **Files to include**. Try case, whole-word or regular expression matching for text.
3. Choose a result to open its line. A single click normally previews a file. Double-click to keep its tab open. Editing also keeps the tab. For Markdown, **Split** shows the source beside the rendered page, with links and images disabled.
4. Save the change and reopen the file to check it. For a variation, right-click and choose **Duplicate file** or **Copy file** followed by **Paste file as** in another folder. Copies use the last saved content. **Rename file** changes the filename on disk. **Delete file** permanently removes the file and discards its unsaved text.

If a result is missing, narrow the folder or path. The explorer can reach 400 entries per folder and search can reach 100 matches. Some generated, linked and private files are skipped.

| Operation | Supported size |
| --- | --- |
| Edit an existing UTF-8 text file | Up to 1 MiB |
| Copy a file | Up to 32 MiB |
| View images or PDFs | Up to 25 MiB for images, 50 MiB for PDFs |
| Play audio or video | Up to 100 MiB for audio, 512 MiB for video |

<a id="code-navigation"></a>
## Follow a function and use suggestions

Place the cursor on the export call and press **F12** or choose **Code tools → Navigate → Go to definition**. Ctrl-click also works, or Command-click on Mac. Choose the declaration by file and line if several match. Use **Back** (Alt+Left) and **Forward** (Alt+Right) to retrace jumps. Lookup can use related unsaved tabs. Switch to a linked project before editing a read-only result from it.

- In **Editor settings**, try **Coding**, **Reviewing** or **Presenting** in the sample. Set wrapping, font, indentation, line numbers, folding, minimap and shortcuts. Use **Language overrides** for exceptions. Preferences belong to this account on this device.
- For PHP, check namespace aliases and Composer mappings. For JavaScript, TypeScript and Python, check the import path. If a call is resolved dynamically, search for the declaration directly.
- For C# or Dart, open **Definition setup**. Install Node.js 22 or later, the matching SDK and project dependencies. With .NET 10 installed, **Install csharp-ls** can fetch the Roslyn-based C# language server. The Dart analysis server can use the Flutter SDK. Select **Check again** or try **Built-in lookup**. If an import remains unresolved, search the declaration and compare its namespace or import path.
- Try **Ctrl+Space** for word completion in PHP or C#. For inline AI suggestions, configure a local model and enable **Inline AI suggestions**. The model receives redacted text around the cursor. Read the suggested line, then use the displayed acceptance key or **Escape**.

<a id="editor-recovery"></a>
## Reconcile a change made outside the editor

If another editor, build or Git operation changes the file, Prism checks the saved version before writing. In **Review external changes**, compare **On disk** and **Your edits**. Use the arrows to bring across selected sections and adjust the combined text on the right. **Apply to editor** updates the draft. Review it and save separately.

**Keep editing** preserves the draft. Choose **Reload from disk** only if the unsaved work can be discarded. Check **External changes**, **Auto save**, whitespace and line endings in **Editor settings**. **Follow .editorconfig** applies supported project rules. **Restore tabs on launch** reopens saved files.

For a second opinion, enable Git integration, then inspect the time of **Working tree evidence** in Git and use **View diff** to compare with the current commit. In the editor conversation, open **Context** and choose **Saved file content** or **Saved changes from HEAD**. Review **Preview context**, remove sensitive material and select **Include this preview in my next chat message** only when ready. Files classed as private skip ordinary search, save activity, tab restoration and inline assistance.

<a id="terminal"></a>
## Run a command in the right folder

Open **Terminal** in the footer from a direct local connection with **Desktop control**. Terminal runs commands with your computer account’s permissions. It is available on Windows, macOS and the Linux x64 Dev package.

1. Choose **New terminal with profile** to pick an installed shell, such as Zsh, PowerShell, Git Bash or a WSL distribution. A new session may start in your home folder.
2. Check the directory with `pwd` or, in Command Prompt, `cd` with no arguments. Use `cd` with the quoted project path shown in Programming. Check again and run `git status` in a Git project to confirm the branch.
3. Use **Split terminal** for a server and a test command. Check each session’s location. Up to eight sessions can be open, with two panes visible. Drag to resize or use **Maximize terminal**.
4. Interrupt a command with its usual shortcut, often **Ctrl+C**. Choose **End active terminal** to close the session. Hiding the panel keeps sessions on this page.

For a launch failure, check the installed shell and the terminal host requirement of Ruby on Mac or Python 3 on Linux. To ask about an error, copy only the relevant lines into **AI Chat**, check whether Project or Global is selected and remove tokens, personal information and connection strings before sending.

<a id="debugger"></a>
## Pause a console program at a breakpoint

Use a local development account and Node.js 22 or newer. This debugger launches PHP CLI or .NET console applications locally. It cannot attach to a running web server. Watches and expression evaluation are unavailable.

| Launch choice | Before starting |
| --- | --- |
| **PHP CLI** | Enable Xdebug 3 in command-line PHP. Choose a project-relative script or leave the entry blank for the current PHP file. |
| **.NET application** | Install NetCoreDbg. Build in Debug mode with a portable PDB that maps instructions to source. Choose the built DLL with its runtime configuration and matching PDB beside it. |

Save all files. If the project has a console export, place a breakpoint beside the executable line that writes each row using the gutter or **F9**. Open **Code tools → Debug**, check **Breakpoints**, select the launch choice and choose **Start debugging**.

At a pause, **Step into** follows a call, **Step over** runs it and pauses afterward, and **Step out** returns to the caller. **Continue** resumes execution. Choose **Stop** before changing breakpoints. If the highlighted line is stale, rebuild .NET and reset the breakpoint. Each user can run one session per project. A disconnected session expires.

<a id="run-build"></a>
## Install, build and launch

On Windows, the Programming toolbar detects managed actions from saved files and installed tools. On other platforms use [Terminal](#terminal), [Sites](#local-sites) or a saved URL. Dependency and build scripts run on your machine, so review the checkout first.

1. Save your edits and choose **Refresh development status**. Read the reason for any unavailable action. Resolve ambiguous project files or install the required SDK and refresh again.
2. Choose the appropriate dependency action. PHP uses Composer, .NET uses restore, Flutter fetches packages and frontend projects use the package manager indicated by the project and lockfile.
3. Select a build if needed. Frontends need a declared build script. Flutter can target web and supported Android or Windows debug builds with their toolchains. Static HTML needs no compilation.
4. Open **Run options**. Choose a launcher such as Laravel, .NET Web, Flutter web or a supported npm Vite or Next.js script. Press play separately.
5. Check **Output → Local app** for the address and server messages. Use **Commands / Build / Docker** for task output. Open the reported address, sign in with a test account and try the export.

Each project can have one managed app and one development task running at a time. **Stop local app** ends the managed server. **Stop task** interrupts the current job. Review the working tree for changes the command already made.

<a id="docker-custom"></a>
## Start containers or save a custom launch

Managed Docker and command launches require Windows. **Open a URL** works on any host.

Start Docker Desktop and refresh development status. Check the project root for a single supported Compose file and review ports, mounts and environment settings. Prism uses the selected definition without conventional override files.

| Need | Choose |
| --- | --- |
| Build and start services for the first time | **Set up Prism-managed containers** |
| Start the set in the background or restart with the same configuration | **Start containers** or **Restart containers** |
| Recreate after configuration or environment changes while keeping mounted volumes | **Refresh containers** |
| Build again after image input changes | **Rebuild Prism-managed containers** |
| Build from a Dockerfile alone, leaving launch to you | **Build local Docker image** |

Check **Check Prism-managed containers** and **Output**. After interrupting setup, look in Docker for services that already started.

For another workflow, open **Run options → Configure Custom**. Name the setup and choose **Open a URL** for an existing server, or **Run a command** for an executable. Use a template or enter one unquoted argument per line, a project-relative working folder and a time limit. Choose **Save setup**, select **Custom** and press play. A URL leaves server management with its original host.

<a id="local-sites"></a>
## Serve a local site over HTTPS

As the local Desktop owner, open **Local Development → Sites**. Sites serves PHP applications such as WordPress and Laravel, plus static output from frontend and documentation tools. Build or export static content first. All sites use HTTPS with self-signed certificates.

1. Choose **Add site**, fill from the project or browse for the website folder, and enter a local domain such as `harbor.test`. Select **Site type**.
2. Check the served folder. Laravel usually serves `public`. Check `dist` for Vite or Vue, `dist` or `build` for React, `out` for a Next.js static export and `build/web` for Flutter Web. For static HTML, locate `index.html`. Use a single-page app preset if client code handles navigation.
3. Check **Preview** and choose **Add and start**. Wait for **Running**. If the port is occupied, use **Change port** and include the displayed port in the address.
4. Open the homepage and reload a second page directly. If the domain is unmapped, use the displayed `.localhost` address or follow the manual mapping steps. The installed Mac app can request permission to update the mapping. Verify the address before trusting a self-signed certificate.
5. Choose **Link project**, select the project and **Save link** to set **Open local site** in Programming. Choose **No linked project** to unlink it.

For an existing entry, use **Edit site** and check the domain, site type and served folder before saving. Reopen the site and verify a nested page after a change. In Prism Browser, open site information beside the address to inspect the certificate and available cookie, permission and tracking details. A **Local certificate exception** means the browser reported a certificate issue. Avoid sensitive data until you verify the configuration.

If old content appears, check the served folder and rebuild the export. PHP runs with your permissions. Stop or remove an individual site from its row. Removing it keeps the files. **Stop server** affects all hosted sites.

<a id="local-mail"></a>
## Inspect test email in the shared inbox

![Local test mail in Agentic Prism Desktop](../assets/screens/mail.png)

*The inbox shows the local SMTP address and stopped server. Start the server before testing a message with fictional recipients.*

To test a Harbor Notes invitation, use a fictional recipient and point the test application to local SMTP before triggering any message.

1. As Desktop owner, open **Local Development → Mail** and choose **Start server**. Wait for **Running** and check the port. If 1026 is busy, choose **Change port** and **Save port**.
2. Set the test application’s SMTP host to `127.0.0.1` and its port to the displayed value, without authentication or TLS. In Laravel, copy the shown mail settings, remove any local `MAIL_URL` override, refresh cached configuration and restart workers that use old settings.
3. Trigger one invitation. Choose **Refresh** in **Shared inbox**, check the subject and recipient, then open the message to mark it read. Compare the preview, **Plain text** and **Message source**. The preview omits images, active links and external resources.
4. If the message is missing, check the application queue and SMTP target. Only applications configured to use this server send here. The inbox retains the latest 100 messages up to 1 MiB each.

All local sites share this inbox. Treat message source and reset links as sensitive. Delete individual test messages when finished. **Clear inbox** deletes mail for every site after confirmation. Stop the server once other sites have finished testing.

<a id="packages"></a>
## Find a tool or runtime

![Package catalog in Agentic Prism Desktop](../assets/screens/packages.png)

*Check the platform, publisher and license for tools you need. Opening the catalog installs nothing.*

In **Local Development → Packages**, check **Downloads for** and search by category or name. **Clear filters** restores the catalog. For PHP, Node.js or Python, select **Check releases**. Compare the project’s required version, processor, platform and publisher’s license before downloading.

Open the download in Prism or your system browser and follow the publisher’s installation steps. Verify in a new terminal, for example with `node --version`. Refresh the development tools. If detection still fails, check `PATH` and restart Desktop. Installing another PHP version leaves hosted Sites on Prism’s PHP runtime. The popularity ranking counts a year of Homebrew installation events, including upgrades, mainly on macOS.

<a id="database-connections"></a>
## Connect to a database and inspect rows

![SQLite table in Agentic Prism Desktop](../assets/screens/database-table.png)

*The sightings table holds N1 and N2 for the requested day, N3 for the next day and S1 for a different team.*

Open **Database** with project access over an approved local connection or HTTPS. Supported engines are MySQL, MariaDB, PostgreSQL, SQLite and Microsoft SQL Server, subject to the installed drivers. Even a local workspace can reach production. Verify the environment and use read-only credentials for exploration.

1. Open **Project connections**. Review the engine and destination. Prism can detect supported settings from `.env`, `.env.local`, `.env.development` and `.env.testing`. A saved reference follows later configuration changes.
2. If detection cannot resolve variables, sockets or URLs, use **Add custom connection**. Enter the engine, host, port, account and database as applicable. SQLite requires an existing project file. SQL Server requires SQL Server authentication, Microsoft ODBC Driver 18 and a trusted server certificate.
3. Choose **Save and connect**. If a driver is missing, check the available Prism runtime. Use **Add schema**, expand the schema and choose a table to preview up to 1,000 rows. Compare server and schema names across tabs.
4. Under **Database settings**, use **Check connections** if a connection fails to restore. Recheck the service, credentials and current configuration.

Prism remembers encrypted credentials or a configuration reference for this account and project. **Remove schema from explorer** closes the schema’s table tabs and leaves the database intact. Removing a connection deletes its private query drafts and preserves project query files.

<a id="sql-editor"></a>
## Check a filter, run SQL and save a query

Choose **New query** on a schema or **Edit SQL** in a table preview. Verify the server and schema above the query. Enter one statement of up to 32,768 characters with literal values. Use `SELECT` to read data. Supported changes include `INSERT`, `UPDATE`, `DELETE` and selected changes to tables, views or indexes.

![Query editor and results in Agentic Prism Desktop](../assets/screens/sql.png)

*The query filters by team, station, date and visibility. Compare the returned IDs N1 and N2 with the two records expected from the export.*

**An explicit schema in the SQL overrides the picker.** On SQL Server, unqualified names use the login’s default schema. Include the intended schema in each table name.

The fictional `sightings` table stores a local date and a visibility flag for each observation. Adapt the read to your schema, then choose **Run** or press Ctrl+Enter or Command+Enter.

```sql
SELECT COUNT(*) AS expected_rows
FROM sightings
WHERE team = 'North'
  AND station = 'Harbor Point'
  AND date = '2026-05-04'
  AND visible = 1
```

Check that the test account belongs to the North team. Compare the count with all exported data rows, excluding the header. Check the actual sighting IDs too. A missing row and a duplicate could leave the count unchanged. A preview can show up to 1,000 rows, 512 columns and about 2 MiB. Long cells may be shortened. **These display limits never restrict a write.**

Before an update or deletion, use a separate `SELECT COUNT(*)` with exactly the proposed condition. Review **Confirm database changes**. Check the target and statement again before **Apply changes**. Confirmation works once for two minutes. Changes apply immediately and Prism cannot undo them. Verify the affected rows with a fresh read. Inspect the database before retrying a timeout. `DROP` and `TRUNCATE` can remove tables or all their data.

Enter a name and choose **Save**, or **Save as** for a copy. Saving alone runs nothing. Select a name in **Saved queries** to read it. Its play button executes the statement.

<a id="schema-diagrams"></a>
## Trace declared relationships with an ERD

For MySQL or MariaDB, choose **ERD** beside a connected schema. An entity relationship diagram shows declared links visible to your account within that schema. Hover over shortened names. **PK** marks a primary key and numbers show the order of its parts.

Follow the line from a sighting to its station, or open **Declared relationships** and read the column pairs. Match every pair in a composite key. Open both table previews to check values. Missing connections may reflect permissions or absent foreign keys. Matching column names alone do not create a line.

Select the tab again after a timeout. For schemas exceeding 40 tables, 1,200 columns or 400 relationship-column entries, inspect the relevant tables individually.

<a id="project-files"></a>
## Share SQL without publishing project data

Where project files are enabled, a saved query creates a readable JSON file in `agentic-prism/queries/`. It contains the name and SQL, excluding connection settings and results. **Save to project** moves a private draft into this scope after confirmation.

1. Review the SQL, comments and name for secrets and personal data. Stage only reviewed files and inspect the Git diff before sharing changes or deletions. Review optional `agentic-prism/shared/scan-context.json` separately. Keep `agentic-prism/context/` and `agentic-prism/private/` out of Git.
2. On another computer, open the same branch and read the query in **Saved queries** even before connecting. Select **Connection and schema** on that computer and **Save** the local target. Review the SQL and target again before running it.
3. Exclude the entire `agentic-prism/` folder from Test and production deployments, including tracked files. Check the project’s `.gitignore` and these archive rules in the root `.gitattributes`.

```gitattributes
/agentic-prism export-ignore
/agentic-prism/** export-ignore
```

For other packaging tools, exclude the directory in the copy step too. Inspect the final package, serve only public output, block web access to the folder and remove any deployed copies.

<a id="browser"></a>
## Group tabs, save bookmarks and find a download

![Prompt Browser in Agentic Prism Desktop](../assets/screens/prompt-browser.png)

*The address bar, tabs and web research box share one workspace. The account connection prompt explains why hosted research is unavailable here.*

Open **Browser → New tab**, enter the test site address and press Enter. Use **Back**, **Forward** and **Reload** or **Open in system browser**. Sites open externally when embedding is unavailable. Desktop guests have limited browsing features. Sign in for the hosted workspace and developer tools.

- Drag tabs to reorder them. Ctrl-click or Command-click several tabs and choose **Actions → New group**. Name and color the group, then **Save group**. Click its heading to collapse it. Each window holds eight tabs. Use Ctrl+N or Command+N for another window. A matching address may select an existing tab.
- Choose **Bookmark this page**. In **Bookmarks**, arrange pages and groups, edit labels and assign icons. After exporting, open **Downloads → Show in folder** and inspect the completed CSV.
- Open **Browser settings** to select DuckDuckGo, Google, Bing or Yahoo for web and image searches. Inspect **Domain history** and clear it if needed. **Export browser settings** saves JSON that can include full URLs, saved searches and history. Confirming an import replaces this account’s local settings, history and open tabs on this device.
- Check audio and microphone indicators. Mac and Linux Dev block camera and screen sharing. On Mac, a focused secure or loopback page can request one-time microphone access.

<a id="web-inspector"></a>
## Diagnose an export that appears to do nothing

Windows Desktop integrates WebView2 **Developer tools**. On macOS and Linux Dev, use detached DevTools where available. For an external page, use your system browser’s tools.

1. In **Network**, clear the log, reload, then select Export once. Try **Preserve log** across navigation or **Disable cache** to test a fresh request. Filter by request name or type and compare status, size and time. A failed request and a button that never sends one lead to different investigations.
2. In **Console**, filter by level and check messages at the moment of the click. Use **Run** only for JavaScript you understand. It executes with your current website session.
3. In **Elements**, refresh the outline, choose the button and inspect **Computed styles** or search **HTML source**. Try **Apply CSS** for a temporary layout change. The outline is limited. For deeper inspection, use **Open DevTools**.
4. Save any permanent fix in the project source. Reload to clear temporary CSS, repeat the same action and check the actual file. Restore your normal logging and cache settings.

<a id="browser-addons"></a>
### Choose the right extension

Use [Extensions → Add Extension](08-growth.md#install-web-extension) for Prism tools. For add-ons that operate inside website tabs, use the browser’s own controls.

On supported Windows builds, **Browser settings → Extensions → Add extension folder** loads a trusted unpacked extension. Review its permissions and keep the folder available. **Disable** and **Remove** affect website tabs on this device. Some toolbar features may be unavailable.

<a id="web-research"></a>
## Ask Codex for sources

In Windows Desktop, choose **Preview in Prism** for an eligible public HTTPS citation. The preview keeps main-page navigation on that origin. **DevTools** inspects the preview in a separate window. Choose **Back to research** to return to the search. Use the citation title for an external browser when preview is unavailable.

**Search with Codex** sends a hosted research question separately from project files, chats and website cookies. Leave out confidential details. Connect with **Connect my Codex** if prompted. Desktop guests can use **Connect Codex → Continue in ChatGPT** for a separate Browser connection. Local models cannot perform this hosted search.

Try “Which published CSV format documents explain how to represent a double quote inside a field? Show the original examples.” Include the relevant version, region or dates within the 2,000-character limit.

Use **Images**, **Documents**, **Research**, **Factual Evidence**, **Verified Evidence**, **AI Generated** or **Human Content**, combine filters or leave them unchecked. Wait for one search to finish before starting another. Change result tabs to inspect the same search. **All** lists each source once.

Open the numbered citations. Check the passage, publication date and publisher. **Verified Evidence** requires multiple hosts, which can still share an original source. Authorship categories depend on available disclosures or documented contributions. Image previews are limited to supported Wikimedia Commons assets. If results are sparse, relax filters or narrow the question.

Next, [turn the export check into a repeatable test](05-quality.md#test-workbench).

---

[← Delivery and releases](03-delivery.md) · [Guide home](../README.md) · [All topics](index.md) · [Testing and System Audit →](05-quality.md)
