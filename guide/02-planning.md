[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-2)

# Product planning

<a id="about-purpose"></a>
## Understand the project and set its direction

In **Automated Planning**, use **About** to check what the system found and **Purpose & Inputs** to tell it where you want to go. A planning scan compares that direction with committed work. A separate decision moves the proposed work to the Board.

![Purpose story in Agentic Prism Desktop](../assets/screens/purpose.png)

*These three draft answers describe the intended audience, task and value. Review them before confirming the project purpose.*

| Question | Where to look |
| --- | --- |
| What does our current project do? | [About and Purpose](#about-purpose) |
| What did the scan use and why is it waiting? | [Run a scan](#planning-scans) · [Manage the queue](#scan-queue) |
| Is the idea worth pursuing? | [Business Plan](#business-plan) · [Evidence and experiments](#business-decisions) |
| What should we build first? | [Product Plan](#product-plan) · [Architecture Advice](#architecture) |
| Does the change meet the goal? | [Product Alignment](#product-alignment) |
| Are the proposed tasks ready for the team? | [Approve Board transfer](#plan-transfer) |

#### Read the evidence first

Open **About**. Choose **Generate AI Understanding** for a first profile or **Refresh AI Understanding** to update one. Review the proposed sources before **Queue Read-Only AI Scan**. Follow progress, then compare the description of users, benefits and capabilities with **Captured source evidence**. Review the date, model, confidence, risks and unanswered questions.

For Harbor Notes, an early brief might promise an export that respects filters. Check whether the described feature comes from that brief, a current code path or a test. Keep planned and observed behavior separate. If the refresh fails, the earlier profile remains. Check **Runtime Controls** and use **Retry Read-Only Scan** when offered.

#### Confirm the goal

In **Purpose & Inputs**, describe the customer, job, benefit and measurable outcome. Include delivery method, audience, maturity and business choices where known. Identify immediate priorities, constraints, sensitive data, non-goals, upstream projects and downstream users. Leave genuine unknowns undecided.

> Harbor Notes helps coastal researchers share field observations. A researcher should be able to export all matching sightings for the selected date, station and team in under a minute. Exclude private notes and other teams’ records and preserve existing CSV columns. Leave scheduled reports outside this cycle.

For AI suggestions, **Use in form** fills a draft answer. Edit it and choose **Confirm purpose** to adopt it. For an open question, enter the answer and optional context, then choose **Save answer for AI**. Check the author and confirmed revision. If another edit arrived first, reload and reconcile both changes.

Confirmed direction guides future plans when older documents disagree. Saving leaves existing analyses and Board work intact. [Run a new scan](#planning-scans) when ready.

<a id="planning-scans"></a>
## Run Automated Planning

A planning scan uses hosted AI and live web research. Local inference alone cannot run it. Review sensitive material before submitting. Selected code, documents, Board activity and planning context can reach the provider. Larger scans can consume substantial Codex usage.

#### Choose the evidence

1. [Verify the repository](01-start.md#project-setup) and [connect Codex](01-start.md#codex-connection).
2. Check the exact **Development** (`dev`) commit. Local edits, untracked files and changes confined to other branches are excluded. If an export fix exists only on a review branch, expect the analysis to describe the earlier behavior.
3. Check that the product brief and backlog are committed or registered privately. For a separate operations repository, check its own `dev` commit and that the operations folder sits inside it.
4. Review the confirmed Purpose. Keep **Work on plans** off to prevent new automatic pickup while evaluating the results. Inspect [queued and active tasks](06-operations.md#operations-map) separately. Previously queued work can still start.

#### Choose the scope

| Goal | Action |
| --- | --- |
| Scan this project once | **Automated Planning** → **Scan** → **Run scan now** works even with **Scan & plan** off. |
| Scan several projects once | In **Global** → **Plan with AI**, enable **Scan & plan** for each eligible project, choose **Save changes**, then **Scan all projects**. |
| Scan daily | Check the scheduler and worker in **Runtime Manager**. Choose **Resume automatic scans** and verify the next time. Scheduling starts paused and defaults to 02:15 Amsterdam time. **Pause automatic scans** stops future scheduled runs while current work continues. |

Open **Latest Scan** and check **Product Plan**, **Architecture Advice**, **Business Plan** and **Purpose & Inputs** individually. Retry a failed section while retaining accepted changes. **Scan History** records the source commit and outcome. A scan alone starts no implementation.

<a id="scan-queue"></a>
### Resolve delays without blocking unrelated projects

![Planning controls in Agentic Prism Desktop](../assets/screens/plan-with-ai.png)

*The project is registered but automatic scanning and work pickup are off. Check each setting before expecting a plan to advance.*

Portfolio scans process one project attempt at a time. Open **Scan** → **Latest Scan** → **View queue** → **Manage global scan queue**. Check for an existing request, its position, stage and last signal before submitting another. Estimates reflect past durations.

| Symptom | Next step |
| --- | --- |
| Several projects stopped progressing | Check the planning worker in **System health**. Choose **Retry worker** or **Check queue and retry worker** to pick up waiting work. |
| One project has a missing prerequisite | Choose **Move project to Needs attention**, describe the cause and select **Hold project scans**. Other projects can continue. |
| Only one stage should wait | **Add a dependency gate**. Select the waiting project, required project, stage and proof. For example, hold **Go live** until the journal API version supporting date filters is deployed. Earlier planning and implementation can proceed. |
| The prerequisite is now satisfied | Verify the actual version or result and choose **Record prerequisite evidence**. For a held project, also choose **Resolve and resume project**, describe the fix and select **Return project to queue**. Check the new position. |
| A waiting request is obsolete | Check every included project before confirming **Cancel request**. Running scans cannot be cancelled here. |

Expand the attempt in **Scan History**. Inspect the failure, evidence sources and **Context manifest**. Look for an automatic retry or later resolution before rerunning work.

**Compile scan and clean up history** runs a fresh assessment. Success retains the latest three local scans in detail and compacts older context. Failure preserves history. Shared Server contributions remain separate.

<a id="business-plan"></a>
## Decide which opportunities deserve work

![Business plan in Agentic Prism Desktop](../assets/screens/business-plan.png)

*Begin with a decision about the product stage. Use the other sections to record evidence for customers, value, costs and risks.*

In **Automated Planning** → **Business Plan**, your answers update Purpose. AI analysis has separate revisions. A saved answer can be newer than the report.

| Section | What to record for Harbor Notes |
| --- | --- |
| **Purpose** and **Team** | Product maturity and who can test, implement or support the idea. |
| **Value**, **Customer** and **Alternatives** | How researchers share observations today, who prepares the report and what manual steps they repeat. |
| **Next proof** | A short test of whether a researcher can export the correct day without cleaning the file manually. |
| **Economics** and **Support** | Possible revenue, support needs and assumptions. Use **Skip for now** for unknowns. |

Choose **Save and continue** as you go, or **Review decisions** → **Save all decisions**. Saving includes edits across tabs. Save before opening the report. If you have project review access, choose **Open decision brief**. Run a planning scan if the report is empty.

- In **Investment Brief**, identify the major claims. Check dates and original publisher sources.
- In **Customer & Market**, compare alternatives with the actual workaround.
- In **Growth Engine**, treat suggested pricing and retention as hypotheses.
- In **Proof & Roadmap**, compare the next test, risks and milestones with the current Purpose revision.

Under **Recent changes**, choose **Inspect saved state** to compare earlier decisions. Return to current decisions before editing. Standard planning can produce all 19 sections with optional business AI research off. A business narrative and pricing hypotheses still need separate financial calculations and forecasts.

**Export carefully.** **Print / Save PDF**, **View PDF** and **Download PDF** cover the full report. Filtering decision records by scope leaves the project narrative in the report. For counts and review status without names, notes, prices or links, choose **Preview limited PDF**. Inspect it before download and keep copies private.

<a id="business-decisions"></a>
### Follow one claim from observation to decision

Choose **Add evidence or design a test**. Scope groups related records without granting access. The numbers below are practice data for Harbor Notes.

1. **Add an observation.** Record the method, date, totals, source and limitations. Capture both supporting and contrary evidence. For example, two researchers manually removed unrelated rows, while one already had a reliable script. Leave out names and private messages.
2. **Propose an opportunity.** Assign an owner, next action, alternative, measurable test and reason to reconsider. Weigh contrary evidence before prioritizing, accepting, deferring or declining the idea.
3. **Design an experiment.** Define the sample, dates, baseline, threshold, minimum size and safety limits. For example, require at least 18 of 20 participants to export the correct rows within a minute. Stop if any file contains another team’s data. Record when to continue, change or stop. Choose **Save design**, **Approve design**, then **Start experiment**. Starting freezes the criteria.
4. **Record result.** Enter cumulative totals. For 16 successful participants out of 20, enter 16 as numerator and 20 as denominator and sample size. With the example criteria, the sample is large enough but the time-and-accuracy target was missed. Review safety separately. Leave an undersized sample open. Choose **Supersede** if criteria must change.
5. **Model capacity.** Enter starting units, fixed change, a limit and 1–60 periods. Choose **Save scenario** → **Compare a variation**. Inspect the first period above the limit, for example when weekly support requests exceed team capacity.
6. **Review this condition.** Verify the package, status, owner, evidence, reason and expiry. Choose **Save review**. Recheck a changed candidate. Corrected, disputed or revoked evidence can reopen reviews. History preserves prior decisions.
7. For an accepted opportunity with a verified scan citation in scope, choose **Investigation** or **Implementation plan**. Enter dependencies and select **Preview plan item**. Resolve blockers, then **Link existing work** or **Include in strategic plan**. Board transfer still needs approval.

Optional business AI research starts off. Enabling it allows future scans to send selected evidence to the provider. Review challenges separately. Proposed experiments begin as drafts.

<a id="product-plan"></a>
## Review the plan before adding work to the Board

Open **Automated Planning** → **Product Plan**. Read the objective, **Customer outcome** and **Business outcome** together. Each project has one open planning cycle. Scans can refine the cycle while the team finishes earlier work. For an empty plan, confirm the priority in **Purpose & Inputs**, run a scan and inspect **Scan History**.

1. Read **Next**, **Later** and **Explore**. Expand each item for its stable key, status, next action, dependencies and **Acceptance checks**. Follow every prerequisite to its own item.
2. For an **Investigation**, identify the question, evidence needed and reviewer. For example, determine whether the date difference comes from pagination or time-zone conversion. For a **Branch plan**, check that proposed commits, likely files and the verification command could demonstrate the intended result.
3. Under **Exact planning evidence**, compare **Exact dev SHA** with the expected Development commit. Record the cycle, revision and **Plan digest** so another reviewer can inspect the same plan.
4. Read **Latest material delta** and **Refinement history** for additions, changes, splits, merges and retirements. A scan with no material change can retain the same revision. **Archived transferred cycles** preserves earlier delivery records. Update Purpose and scan again when priorities change.

<a id="architecture"></a>
### Compare the two architecture diagrams

In **Architecture Advice**, check the cycle, revision and capture date. Run a planning scan if no assessment exists. A completed assessment can recommend keeping the current setup.

Trace the same user action through each diagram. For Harbor Notes, follow a request from the export control to the application, the database query and the returned file. If the proposal introduces a queue, consider how a user learns that the file is ready and who can retrieve it.

Compare each component with the listed sources. Separate checked configuration, declared dependencies, proposed changes and unknowns. A queue library alone cannot show whether a worker is running. The diagrams describe captured evidence. Verify current infrastructure separately.

Read **Observed signal**, **Recommendation** and **Expected impact**. Expand **Tradeoffs and timing**. Weigh urgency and confidence against effort, added failure modes and the date to revisit. Compare earlier advice in **Revisions**, then **Return to latest**.

For an eligible recommendation choose **Add to plan** once. Check **Linked to plan item** and its number in Product Plan. This leaves infrastructure and Board work unchanged. If the action is missing, check for an existing link, a historical revision or a plan that cannot accept work.

<a id="product-alignment"></a>
### Check the user outcome against the actual revision

![Product alignment in Agentic Prism Desktop](../assets/screens/product-alignment.png)

*Review the decision between changing the work and changing the direction. This workspace has no completed alignment scan yet.*

A download can contain exactly the right observations while a researcher still spends three minutes finding the export control. Check correctness and the time-to-export goal separately.

- **Development.** In **Product Alignment**, verify the last completed scan, Development commit and confirmed Purpose revision. Refresh stale or unverified evidence with a planning scan. Choose **Development view** for the Build step. Match **Planning action** and **How to verify** to **Work and acceptance checks**, then inspect the linked Board task.
- **Release.** Match the displayed commit to the candidate in **Release readiness**. Compare overall alignment, code state, objective and readiness. Read the most serious findings and proposed refinements before opening the release gate. **Review history** compares cycles and attempts. Refresh a running assessment or inspect a failure and retry the same candidate from Releases.

Use **Preserve** to identify behavior worth keeping. For **Correct course**, narrow the change. For **Test an opportunity**, weigh unexpected benefits against the goal. For **Gather evidence**, specify the missing proof. The latest completed release assessment informs future planning. Its score grants no release approval.

<a id="plan-transfer"></a>
### Approve the complete plan for the Board

**Approval includes every remaining eligible item across Next, Later and Explore.** If an item should stay outside the Board, pause and revise the plan first.

1. On **Team Board**, finish active Story Items. Review Investigation findings and reach **Concluded**. Parent Stories and completed history can remain.
2. In **Product Plan**, inspect **Transfer state**. Verify the revision, source commit, dependencies, business decisions and required approvals. Resolve changed evidence.
3. Expand **Approve the complete plan for the board**. Check task count and prerequisites. Choose **Review approval**, verify project and revision again, then **Approve and add complete plan**. If the Board or plan changed, reload both and repeat the review.
4. Match the parent Story, children and dependency links on **Team Board**. Expect ordinary implementation work in **Ready** and investigations or items needing further business review in **Intake**.
5. Check the transferred items in the plan. When none remain, the plan enters delivery. Identical retries avoid duplicate cards. The cycle can close after its linked work finishes.

An older **Future Plan** may offer individual selection. Include unfinished prerequisites with each dependent item. Unselected items remain proposed. Work without supported verification can stay in Intake.

Manual transfer creates cards without claiming an implementation slot. With a standing authorization for daily delivery and **Work on plans** enabled, Prism can transfer the plan automatically once the outstanding Board work finishes and request eligible tasks through [AI Intake](03-delivery.md#work-intake). Check the [automation settings](03-delivery.md#automation) before clearing the last item or approving a transfer.

---

[← Desktop and Codex](01-start.md) · [Guide home](../README.md) · [All topics](index.md) · [Delivery and releases →](03-delivery.md)
