[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-5)

# Testing and System Audit

For **Harbor Notes**, a CSV export should include every sighting that matches the date, station and team filters across all pages. Private notes stay out of the file. A useful test catches both missing records and accidental disclosure. Use a disposable environment, synthetic accounts and a known set of records.

| Question | Where to look |
| --- | --- |
| Which tests ran on this checkout? | [Testing workbench](#test-workbench) |
| Can a user complete the journey? | [Playwright and linked services](#browser-tests) · [Screenshots](#screenshots) |
| How can I repeat a case or cover a gap? | [Test Data](#test-data) · [Suite setup and AI authoring](#test-authoring) |
| What did the scan check or skip? | [System Audit](#system-audit) · [Scan history and assessments](#audit-history) |
| What dependencies will ship? | [Dependency licenses](#licenses) |

### Example acceptance checks

| Set up | Exercise | Inspect |
| --- | --- | --- |
| Three North team sightings at Harbor Point on 4 May, shown two per page | Filter to that team, station and day, then export | The existing header and three distinct data rows, including the second page |
| A private note, a South team sighting, a sighting at another station and one on 5 May | Export with the same filters as a North team member | None of the four excluded records appears. Check every column for private data. |
| A North team member with no South team access | Request the South team’s export directly | The request is denied and no South team data is returned. |
| A sighting description containing a comma, a quote and a line break | Read the file with a CSV parser | The original text survives in one field. |
| A date with no matching sightings | Export again after a successful download | Only the existing CSV header remains. |

These are proposed checks for the sample project. A screenshot can show the selected filter. Inspect the downloaded file to verify its contents.

The [capture notes](screens.md#evidence) distinguish the tests actually executed in Harbor Notes from the acceptance checks you would still need to add.

<a id="test-workbench"></a>
## Discover cases and run a selection

Open **Testing** on the saved project. Use the left sidebar to switch between the project menu and **Test Explorer**. Discovery reads PHP/Laravel, C#/.NET, Dart/Flutter and JavaScript test declarations. Dynamic cases may only appear when their framework reports results. Running tests executes project code, so verify the checkout, database and services first.

1. Open **Test directories & settings**. Under **Project capabilities**, check SDKs, dependencies and commands. Manual runs and [automated verification](03-delivery.md#verification) can have different prerequisites.
2. Enter nonstandard test directories one per line relative to the project. Save settings. To override grouping, set **Test category directories** and save those too.
3. Choose **Discover test cases** after adding, moving or removing tests. Discovery skips symbolic links and files over 2 MiB.
4. In **Latest results**, choose **Unit Tests**, **Playwright Tests**, **Security Tests** or **Performance Tests**. The last two group executable tests by folder, name or tag. Search or filter by framework. Select a test name to read its source without losing your selection. Switching category tabs clears the selection.
5. Tick the desired cases and choose **Run selected**. **Run visible** runs all explorer matches. The outcome filter only narrows the results table. Keep each request to 2,000 tests or fewer.
6. Expand **Current execution** for output or choose **Cancel this run**. Inspect **Failure details** and **Updated** for each case. Save a fix, rerun the failing selection and then run the wider relevant suite.

**Read the timestamps.** Unselected cases retain earlier results. Preserve evidence you need before repeating a run. The workbench keeps the current result per case and can remove earlier output and artifacts. A successful command can still be incomplete when the framework returns no individual outcomes. Individual native runs need compatible PHPUnit, .NET or Flutter support. For dynamic or JavaScript cases try **Suite setup & test authoring → Run configured test suite**.

<a id="browser-tests"></a>
## Run Playwright against the website and its services

Suppose Harbor Notes has a separate notes API. Register both projects and install test dependencies. Match the project’s Playwright major and minor versions to the shared runner.

![Playwright results in Agentic Prism Desktop](../assets/screens/test-results.png)

*All three Playwright cases passed in a separate local run. The demo displays the imported results. Current execution has no active run.*

1. In **Test directories & settings**, enter the main **Local testing application URL**. If discovery chose the wrong suite, provide a Playwright configuration path. Save settings.
2. In **Project Links**, choose **Link project**. Select the registered API, assign a unique alias such as `notes-api` and enter its local address. Use HTTP or HTTPS on loopback or a `.localhost`, `.local` or `.test` domain. Leave credentials out of the address.
3. Under **Hosting**, choose an existing host, a saved Run launcher or Docker Compose. Choose **Save project links**. Start external hosts yourself. **Run project / linked services** requests supported launches and checks reachability.
4. Open both addresses. Verify that each serves the intended test application. Resolve any missing required service first.
5. In **Latest results → Playwright Tests**, use **Play** beside the export journey to watch that case. The dedicated Playwright window shows a read-only tab for each test page. For a batch, set **Show browser** before choosing **Run selected**. Clear it to run in the background.

Chromium starts on demand and isolates each run. Closing a live tab leaves the run active. Use **Cancel this run** to stop it. A project can overlap one browser run and one native run. Stop the shared browser once all tests and captures finish.

Check **Current execution** and **Screenshots → Errors**. If the test stops at sign-in, verify the local address and authentication fixture. If export completes but counts differ, compare the account and filters with a [read-only database check](04-development.md#sql-editor).

<a id="performance"></a>
## Measure a slow page, request or job

Open **Performance** in Workspace Testing. The **Performance Tests** results tab lists executable tests. The **Application performance** panel works with timing samples. Choose one source for your first comparison.

| Question | How to collect evidence |
| --- | --- |
| Is the local endpoint consistently slow? | Set the local testing URL to a safe loopback endpoint. **Run 5 checks** sends five sequential GET requests without cookies or redirects. Each has a five-second and 2 MB limit. A sign-in redirect will not measure the authenticated page. |
| Which browser request took the time? | On Windows, choose **Open & monitor**. Keep the Prism Browser inspector open and repeat the action. Look for pages, fetch and XHR on the selected origin. |
| Did the database or a worker take the time? | Where available, **Record server activity** measures this Prism installation’s routes, database time and queue attempts for up to 15 minutes. For another application, import its timings. |
| How can I compare repeated jobs? | **Import timings** accepts a local-origin HAR or JSON/JSONL operation timings. Only the last 5,000 records are examined. On supported browsers, **Follow timing log** rereads JSONL every four seconds for 15 minutes. Use route templates and omit personal data. |

Filter by source so a browser and server sample for one request do not count twice. Job times exclude queue wait. Set separate request and job budgets in milliseconds. With fewer than 20 samples, P95 equals the slowest sample. Repeat the same workload after a fix and compare like sources.

<a id="dependency-inventory"></a>
## Review dependencies before looking up advisories

In Workspace Testing, open **Security → Scan dependencies**. This local step reads package metadata without installing dependencies or contacting an advisory service. It covers npm lockfiles and shrinkwrap, `composer.lock`, `Pipfile.lock`, pinned `requirements.txt` entries and NuGet `packages.lock.json`. Hidden directories, installed dependencies, build output, Prism context and symbolic links are skipped.

1. Open **Review package inventory**. Check pinned versions, installation hooks and integrity metadata. A missing package may be outside the scan’s coverage.
2. **Check OSV advisories** sends all listed package names, versions and ecosystems to OSV.dev, including private names. Source files stay local. Skip the lookup if those identifiers must remain private. **Stop after batch** lets the current batch finish.
3. Separate local signals from published advisories and malicious package reports. Check the affected version against the lockfile. The inventory does not inspect file contents or replace antivirus.
4. For help, inspect the preview before choosing **Send for review**. This sends selected findings to Project Chat using the configured AI runtime and project context. Verify suggested changes and rerun the relevant tests.

Use **Security Tests** for executable cases and [System Audit](#system-audit) for broader project evidence.

<a id="screenshots"></a>
## Capture a page, signed-in view or error

In **Testing → Screenshots**, verify the local URL and start all required services. Choose **Start** for the Playwright browser. **Generate screenshots** becomes available when the browser is running. Prism follows links and tries likely Laravel, .NET and Flutter pages. Define explicit targets for hidden screens and particular states.

1. In **View coverage targets**, choose **Add view**. Supply a unique view key, name and complete local URL. For a detail page, use the actual ID of a synthetic record.
2. Select **System** for a normal screen or **Errors / validation** for a failure state. Choose anonymous access or supply a **Profile ID** from [Test Data](#test-data). For a signed-in capture set `data.authFixture` in the profile to the path of a private Playwright storage-state JSON file inside the project. Use a project-relative path. Keep the file out of Git and treat it as a credential. The crawler can visit linked local services with this profile, so verify every configured address.
3. Optionally add JSON steps to click, fill or check controls. Adapt the selectors below to an actual test form. Steps can submit data.
4. Choose **Save coverage targets**, then **Generate screenshots**. Inspect both **System** and **Errors**. Check the profile, timestamp and visible state. For a pending or failed target, check the URL, sign-in state and selectors before retrying.

```json
[
  {"action":"fill","selector":"#email","value":"invalid"},
  {"action":"click","selector":"#submit"}
]
```

The gallery contains full-page PNGs captured at a 1440 × 1000 viewport. Repeating the same view, profile, viewport and state replaces that image. Preserve needed comparisons first. Each capture stops at four minutes or 1,000 visited targets. Review images for sensitive details before sharing.

<a id="test-data"></a>
## Repeat a scenario with different people and inputs

In **Testing → Test Data**, create synthetic profiles for a field researcher and a team lead. A profile’s role label alone grants no permissions. Set up the corresponding test accounts and authentication separately.

![Test Data workspace in Agentic Prism Desktop](../assets/screens/test-data.png)

*Choose whether a test needs a synthetic profile, an API payload or a database import. No production data is loaded here.*

1. Choose **Add profile**. Enter an ID, name, role and synthetic JSON data. Keep passwords, tokens and cookies in the project’s private authentication setup. Add a payload for the filter, with named variants such as “Three matches” and “Empty station”. Each variant needs `id`, `name` and `data`. Choose **Save test data**.
2. In **Suite setup & test authoring → Profiles & payloads**, add each desired profile and variant combination. For bulk edits, update the JSON and choose **Apply to draft**. Choose **Save project fixtures**.
3. In **Playwright UI & API**, select cases and one to three iterations. Use `@ui` or `@api` tests, or **All tests in this suite** to include untagged cases. Choose **Run tests**.
4. Check results by combination. Two profiles paired with two variants give four combinations. Three iterations of those combinations give twelve scenario runs. Limits are 12 profiles, 12 payloads, 12 variants per payload and 12 combinations, for up to 36 runs over three iterations.

Suite code must read `testInfo.project.metadata.prismScenario`. Workbench tests use `prismTestData` and `prismProjectLinks` under the same metadata. If all variants behave identically, inspect the test’s handling of these inputs.

### Import a repeatable database fixture

Check `.env.testing` for `APP_ENV=testing`, a loopback host and a database named like `test_harbor`, `harbor_test` or `harbor_testing`. Hyphens are supported too. Protect private credentials and make sure existing test data can be replaced.

Choose **Add import** and specify the type and project-relative path. Supported inputs include MySQL files, PHP or Dart scripts, Laravel seeders and .NET fixture projects. SQL imports require the MySQL client and disallow database switches and file loading. Choose **Save imports**. Review the target again before **Run saved import**. Verify the actual rows before running the journey. Discovery and test runs do not automatically run saved imports.

<a id="test-authoring"></a>
## Set up a suite and ask AI for missing tests

In **Suite setup & test authoring → Playwright UI & API**, review the detected configuration, scripts and tests. Select the intended suite and local application URL.

If starting from scratch, choose **Generate Playwright suite**. Review the proposed configuration, smoke test, package scripts, instructions and ignore rules. **Generate foundation** writes approved files locally. Refresh and review again if the project changed. Use **Review Git changes** to check additions and any alternative script names. Install dependencies and browser binaries separately. Start the app and run the starter before committing the reviewed setup.

For a missing case, choose **Generate tests with AI** or **Author unit tests with AI**. Describe the outcome and failure conditions. Optionally select an acceptance brief and list up to eight relevant project files, one per line.

> Test the CSV export for North team sightings at station 7 on 4 May. Seed three matching records across two pages. Exclude a private note, another team’s sighting and records from another date or station. Parse the CSV and assert the exact IDs and row count. Check that quoted text round-trips, an empty date returns only the header and a direct request for South’s export is denied. Limit changes to tests and test configuration.

Choose **Prepare test brief**, then **Review brief in AI Chat**. Verify the private draft, committed starting point and permitted files before authorizing implementation. Keep application changes and private sign-in files outside this request. Review the diff, then use Git to switch to the [accepted test branch](03-delivery.md#focus) in the checkout used by Testing. Check the revision, run the tests and inspect **History & authoring**.

<a id="system-audit"></a>
## Turn a scan finding into a planned fix

Opening **System Audit → Scan Report** shows saved information. Save your work and choose **Run scan** for current evidence. Leave **Audit packages** off for local checks. Enabling it can send package names and versions to configured registries.

![Technical scan in Agentic Prism Desktop](../assets/screens/system-audit.png)

*The scan is queued at 0%. Check the worker and last signal before looking for a report.*

In **Live Report**, search by path, stage or level. Pause follow to inspect an event and use **Jump to latest** to catch up. In **Scan Report**, check the date, revision, local changes and skipped checks before interpreting findings.

| Area | What to verify |
| --- | --- |
| **Project details** and **Source architecture** | Compare the detected stack, commands, structure and inferred service links with the actual project. |
| **Code quality** | Review PHP diagnostics and accessibility checks. Compare dates and revisions for **Test evidence** and **Product QA journeys**. Test rendered pages separately. |
| **SEO** | Inspect pages flagged for missing information and confirm what visitors and crawlers receive. |
| **Security** | Compare **Audit coverage**, **Vulnerabilities** and **Review priorities**. Check direct and indirect Composer and npm packages, configuration warnings and skipped checks. |

Scans sample up to 4,000 files. NuGet inventory has no advisory checks here. Verify deployed API behavior separately from OpenAPI declarations.

**Measure coverage.** Run the project’s coverage tool and save its XML report as `coverage/cobertura.xml`, `coverage/clover.xml` or `build/logs/clover.xml`. Run a technical scan. In **Test evidence** → **Instrumented coverage**, check the report timestamp against the scanned revision. Cobertura counts lines and Clover counts statements. A missing report leaves coverage unknown.

**Trace a user journey.** If the project supplies `docs/verification/product-qa.json`, open **Product QA journeys**. Check the base revision, expand the relevant journey and compare the role, entry point, cases, recorded runs and remaining gaps. For the CSV example, a successful export alone leaves the denied cross-team request untested.

Filter findings by severity and freshness. Expand **Review fix and retest** and inspect the component, source and suggested fix. Follow the source link to the affected line when available. If the file changed, rescan. When available, choose **Add fix to project plan**. Look for a **Planned** card containing the recommendation and retest steps. Authorize implementation separately. After the fix, run the affected tests and choose **Rescan project**.

<a id="audit-history"></a>
## Compare scans and record assessments

**Preserve reports before a third attempt.** History keeps only two project attempts and two recent portfolio batches. A failed attempt can still displace older evidence.

1. Under **Global → Technical Scans**, decide whether to include dependency audits. Choose **Scan portfolio** for visible active projects. Compatible jobs can be reused. Let conflicting work finish before retrying.
2. Under **Scan history**, choose **View activity** or **Open report**. Verify the batch, project revision and final status. Finished counts include failures and partial results. A project can still show an earlier usable report while another runs or after it fails. The general portfolio can mix dates.
3. Compare coverage first. Security and architecture each contribute 25%, vitality 20%, planning and documentation 15% each. Insufficient dependency audit coverage leaves security and overall scores unknown.
4. With export access, save **Full report JSON** or filter a table and download CSV. CSV includes matching rows across pages. Narrow the filters if the export reaches 8 MiB.

In **Security → Compliance**, identify remaining owner and provider responsibilities. In **Test reports & SOC 2**, authorized operators can reference a completed access review, recovery exercise or other assessment. Record the area, result ID, date, scope, status, severity, follow-up and optional revision. Omit personal details and secrets. Confirm authorization and choose **Save evidence**. Use the same area and ID to update a record.

Check **Recorded assessments** for revision differences and dates over 90 days old. These entries stay separate from scores, downloads and release decisions. Recording an assessment does not perform it or certify compliance.

<a id="licenses"></a>
## Review the licenses of dependencies that will ship

As the signed-in Desktop owner, open **System Audit → Dependency licenses**. This view reads the current checkout and compares root Composer and npm inputs with the latest local commit. The npm review supports root version 2 and 3 lockfiles.

1. Check **Review coverage**, **Git baseline** and the input file digests. Restore checkout access or verify the baseline if unavailable.
2. Under **Composer packages** and **npm packages**, inspect **Changes since Git HEAD**. Look for added packages, version changes, updated requirements with unchanged lock records and direct requirements without a matching package.
3. Expand **Locked dependencies** and start with **Review first**. For each exact version, check whether it is direct or transitive. Compare the declared terms with local license files. If evidence is missing, find the matching release or source commit from the publisher. Record the alternative under review where several terms are offered. Escalate unclear obligations to the person responsible for distribution.
4. Choose **Export Evidence** for a JSON inventory. Compare it with the installer, image or bundle and its notices. Check nested projects, other package managers, bundled runtimes, assets, installer prerequisites and development dependencies that enter the final build separately.

Reopen the view after changing dependencies. Before [selecting a release](03-delivery.md#release-package), check that the tests, scans, license review and intended package all describe the revision you plan to ship.

---

[← Programming and data](04-development.md) · [Guide home](../README.md) · [All topics](index.md) · [Operations and recovery →](06-operations.md)
