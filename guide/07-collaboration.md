[Guide home](../README.md) · [All topics](index.md) · [Screens in this chapter](screens.md#screens-7)

# Linked computers and shared boards

Agentic Prism Desktop runs independently. Add Agentic Prism Server when two computers need to agree on who owns a task or compare project scans. Keep one authoritative Server for a shared board. Each Desktop still needs a checkout, tools, sign-in and a working local runner.

[Set up](#server-setup) · [Read saved work](#server-overview) · [Pair](#pair-devices) · [Invite](#server-teams) · [Select a board](#sync-selection) · [Reserve a task](#sync-tasks) · [Compare scans](#shared-scans) · [Recover](#server-recovery)

| Question | Where to check |
| --- | --- |
| Who has reserved the Harbor Notes CSV export? | **Work overview** on Server shows the last accepted owner and revision. |
| Is the export running now? | **AI Operations Map** on the owning Desktop shows local activity. |
| Where are the instructions and checks? | Open the original local task and its evidence. |
| How does the second computer get the code? | Use Git. Verify the checkout and commit on each computer. |
| What did the other computer find? | **Automated Planning → Scan History → Shared project context** compares findings. |

## Which copy owns what?

```mermaid
flowchart TB
    S["Agentic Prism Server<br/>Shared board, reservations and scan findings"]
    A["Desktop A<br/>Local files, tools and work attempts"]
    B["Desktop B<br/>Local files, tools and work attempts"]
    G["Git remote<br/>Reviewed source revisions"]
    A <-->|Board sync| S
    B <-->|Board sync| S
    A <-->|Fetch and push| G
    B <-->|Fetch and push| G
```

For example, computer A can reserve HN-101 while computer B sees the reservation after synchronization. To inspect the implementation on B, share the commit through Git and verify its revision on B. To confirm that A is still working, inspect its local activity. The diagram describes a configured pair of computers. The Desktop screenshot below shows the starting point before pairing.

<a id="server-setup"></a>
## Set up one Server

1. Match the channel on every computer. Pair Dev with Dev, Testing with Testing or Main with Main. A new key cannot resolve a channel mismatch.
2. Choose a host. Use local pairing on the same computer, a [company HTTPS gateway](#company-gateway) on a Mac or Windows host, or the Windows private network listener below. Shared browser sign-in requires a hosted HTTPS site.
3. On the first packaged launch keep **Require sign-in** selected and enter the owner's name, email and a password of at least 12 characters. Choose **Create account**. Expect an empty **Work** board in **Local workspace**. On a hosted site use the operator's account invitation instead.
4. Keep Server running. Check each local project opens successfully before connecting it. If two people need access, [set up the team](#server-teams) and agree on the destination board first.

**On a private host**, **Open automatically on this computer** lets anyone who can launch Server under your operating system account administer the workspace. It does not enable remote access. Change it in **Linked devices → Server access → Owner sign-in**. Before moving a host, set and verify an owner password and back up the entire private app profile, including its installation ID.

<a id="company-gateway"></a>
### Connect a laptop through a company gateway

Use this route if your organization provides a dedicated HTTPS domain and a managed gateway on the Server host. Keep Server and the gateway running. A VPN may be needed to reach the domain. It cannot replace the gateway.

1. **On the host**, the owner opens **Linked devices → Server access → Remote devices**, enters the domain and optional port and chooses **Configure gateway**. Give IT the settings from **Gateway instructions for IT**. Keep the gateway key in protected gateway configuration. Never include it in a device invitation.
2. **Check the connection** with **Copy test** from the laptop. Confirm certificate trust, HTTPS and the same channel. Ask IT to verify that dashboard and login paths are blocked. Stop on a domain, certificate or edition mismatch.
3. **Choose who is joining.** For a colleague, use **Teams → Remote members**, save only the required **Board access** roles, select the member and device and choose **Create invitation**. For a computer you control, use **Linked devices → Invite my remote device**. Personal invitations include private boards.
4. **Transfer the profile and code separately.** The code expires in ten minutes. In Desktop, open **Server Setup → Connect to a company server → Review profile** after pasting the profile. Confirm the domain and edition with the operator. For a private gateway, join the company network and check **Allow this gateway on a private company network**.
5. Choose **Test address**. After verification, enter the code, review the disclosure and choose **Join company server**. Refresh the project list, select an authorized [sync destination](#sync-selection) and confirm a familiar ticket in **Work overview**.

If a gateway address changes, invite the existing company device again. Keep the original project selections available. **Turn off remote access** cancels pending invitations but keeps paired devices. [Revoke access](#server-recovery) for devices that should stay disconnected.

### Allow another computer to reach a Windows host

On the host open **Linked devices → Network access**. Under **Server on this PC** choose the host's private IPv4 address. Enter each approved client under **Allowed device IPs**. The list supports up to 128 individual addresses. Choose **Enable HTTPS** and **Apply firewall rule** with administrator approval. Reapply the rule when addresses change.

Choose **Save public certificate**. Compare its SHA-256 fingerprint with the owner over a separate trusted channel before configuring trust on Desktop. Desktop uses system trust or a configured certificate bundle. If the certificate differs, stop and confirm the host before connecting.

Administration stays on the Windows host. **Turn off** stops private HTTPS access. It leaves device pairings and the separate firewall rule in place. [Revoke a missing device](#server-recovery) explicitly.

<a id="server-overview"></a>
## Read the last saved work

On Server open **Work overview**. Choose a project and device and press **Apply**. Use **Unassigned** for work without an owner. If work seems missing, clear filters and check that your account can read the board.

- Counts follow your filters. **Planned** includes Intake and Ready. **In review** includes Product Review. **Completed** groups Done and Released.
- Find the ticket or title in **Latest saved work**. Check **Project / board**, **Delivery status** and **Board column** separately. A delivery stage can group several columns.
- Compare **Owning device**, **Rev.** and **Last saved** in UTC. Expand **Board connection details** for the Board ID used in manual connections.
- Choose **Refresh** or keep the page visible for about 15 seconds. Check older pages if necessary. Each page shows up to 50 tasks.

If the latest edit is missing, open **Team Board → Connect to server** on the owning Desktop. Review any warning and choose **Synchronize board** when available. Refresh Server. Unsent drafts and live process activity remain on Desktop.

<a id="pair-devices"></a>
## Pair a computer

![Agentic Prism Server Setup in Agentic Prism Desktop](../assets/screens/server-setup.png)

*The Desktop is unpaired. Start a join request from Linked devices on Server, then verify the device and project before synchronizing.*

**Review project names before pairing.** Server can see eligible project names, IDs and columns before you select a board. The pairing list excludes folder paths and repository addresses.

1. Keep Desktop open and signed in. On Server open **Linked devices**. Choose **Link this device** for the host, or **Add device** for another authorized computer. Give it a distinct label, enter its private IP and choose **Send request**.
2. Check both the server address and device name on Desktop. Choose **Join server** only when both match. Use **Decline** for an unexpected request. **Later** lets you return through **Review device join request** within ten minutes.
3. Confirm **Accepted** on Server and **Linked server** on Desktop under **Settings → Agentic Prism Server Setup**. Pairing alone leaves the destination board to be chosen.

| Problem | Next step |
| --- | --- |
| No invitation arrived | On Server use **Test connection** to check the invitation port. **Resend request** replaces the previous invitation. A successful port test grants no access. |
| The decision was interrupted | On Desktop open **Settings → Agentic Prism Server Setup → Unconfirmed responses**. Use **Retry join** or **Retry decline** to send the same decision. **Discard locally** only removes the saved reply. |
| You need a manual HTTPS connection | Review [what a connection sends](#sync-selection). On Server choose **Linked devices → Issue device key**. On Desktop open **Team Board → Connect to server → Use a device key** if offered. Enter the Server URL, Device key and matching Project board ID from Work overview. **Connect project** starts sharing that board. |

The manual key appears once. Keep it private. Desktop encrypts the credential and Server stores a digest. If it is lost or exposed, replace the key for the existing device.

<a id="server-teams"></a>
## Invite a person and grant access

Use a separate Server account for each person. Team membership, board access and permission to use a local checkout are separate decisions. Personal boards start with ordinary write access.

1. On Server open **Teams**, enter **Team name** and choose **Create team**, or open a team you administer.
2. Under **Add a board** create one with the same project and column names as Desktop, or choose **Add existing board**. Check every board for that project first. Adoption moves related boards and shared scan history together. Existing members retain access and the team owner gains Reviewer rights.
3. Enter **Member email** and choose **Create invitation link**. Share the link privately. Server sends no email. The link can be used once within two days. **Replace link** and **Revoke invitation** invalidate it.
4. On a hosted site the recipient opens the link, signs in or creates an account with the invited email and chooses **Join team**. Private Windows enrollment requires a compatible client. Desktop has no **Join a team** form.
5. Refresh **Teams** and set **Board access** for each board. Choose **Save board access**. Have the member confirm the board and role, then pair their computer.

| Role | Authority |
| --- | --- |
| Viewer | Read tasks and shared project scans. |
| Developer | Also claim and edit work and contribute scans. |
| Reviewer | Also move work into or out of protected states and columns. |

Protected states include **Product Review**, **Done** and **Released**. Protected columns include **Ready for testing**, **Testing**, **Ready for release**, **Released** and **Concluded**. Deployment still requires its own approval. Grant **Team administrator** separately. Use **No access** to withdraw a board grant or **Remove** to end membership.

<a id="sync-selection"></a>
## Select the right checkout and board

**Before anyone selects a project**, review existing card titles and scan results, including older work. The first writable sync can send them. Either operator can initiate selection. Choosing the checkout on Desktop first can create a private board with the same name as a team's board.

| Destination | Steps |
| --- | --- |
| Existing team board | On Server open **Linked devices**, choose the computer, find **Projects to sync** and set **Sync destination** to the existing board. Match project and column names, including capitalization. Column order can differ. Choose **Select for sync**. |
| New private board | On Desktop open **Settings → Agentic Prism Server Setup**. Choose the **Linked server** and **Open**. Under **Projects on this device** find the checkout and choose **Select project**. |
| Direct connection | On Desktop open **Team Board → Connect to server**, choose the connection and board, compare **Desktop expects** with **Server returned** and choose **Connect project**. |

Use **Refresh project selections** after a change elsewhere. Check **Selected** on the intended device and verify a familiar ticket and board in **Work overview**. If the checkout is missing, check its folder, visibility and any connection to another Server. One computer cannot bind two checkouts to the same board.

**Deselect** pauses selection-based transfers and can block edits. The association, local drafts and Server history remain. Direct connections and other permissions may still allow access.

<a id="sync-tasks"></a>
## Reserve a task and verify ownership

A claim reserves work for one computer. Server shares identifiers, tickets, titles, status and columns. Parent Stories, descriptions, acceptance notes, chat, source code and tests stay outside this task exchange.

1. Check project membership and Server write access. Open **Team Board → Connect to server → Synchronize board**. Scheduled sync normally checks each minute. Synchronization alone starts no agents.
2. Find an unclaimed **Ready** card such as *Export filtered sightings to CSV*. Choose **Assign to me**. To take the next available task instead, choose **Request another task**. This reserves the oldest eligible Ready card across eligible projects on that device and Server. Check the returned project.
3. On Server confirm the ticket and **Owning device**. A claim has no automatic expiry. If a response goes missing, reconnect and sync the pending request. A fresh request could reserve another task.
4. Make changes on the owner. If two edits conflict, preserve the draft, compare the Server revision and owner and agree which change to keep. Desktop retains unsent edits and prevents deleting a shared card.
5. Refresh **Work overview**. Verify the accepted owner, column and revision before handing work to anyone else.

### Can the second computer run the imported card?

Imported cards cannot run automatically, even after assignment or adding instructions. Desktop may offer **Review private brief**, but this Server cannot return a preview. Arrange execution on the computer with the original local task. For Harbor Notes, seeing the CSV ticket on the second computer does not give it the original acceptance checks.

For locally authored work, the verified owner needs an active pairing and current permissions. Wait for running attempts and requests to finish. Open **Board execution on this device**, choose the model and reasoning level, confirm and choose **Use local execution**. Worker changes stay local until you confirm **Reconcile and return to shared execution**. Prism checks revisions and ownership before queuing claims and changes. Review conflicts and verify the resulting revision on Server.

<a id="shared-scans"></a>
## Compare findings from different computers

Scan findings are shared across boards for the same project. Planning, project chat and voice can use this context. Older and partial planning, technical and product alignment scans may contribute objectives, acceptance ideas, dependencies, architecture, infrastructure, questions, risks and suggestions. The private business assessment stays separate.

1. On Desktop open **Automated Planning → Scan History → Shared project context**. Read the revision, contributing device count, pending local scans and any error. If scans remain local, check the project connection on **Team Board**.
2. Choose **Sync project context** or **Synchronize board**. Both can also send card changes. Check that the expected source appears and the pending count drops. Check connectivity and project write access if uploads remain pending.
3. Expand **Planning observations**. Compare **Revision**, **Device** and **Source** for each variant. Two observations can coexist. An older scan may call the CSV export missing while a newer one finds a draft implementation. Inspect the current files before opening another task.
4. If Prism generates `agentic-prism/shared/scan-context.json`, review it before committing. A manual edit can stop file refresh while database sync continues. Preserve the edits and compare both versions.

Even redacted findings can disclose project details. A Viewer upload can reach Server before rejection, and write access to another board in the same project can allow contributions. Review content before enabling the connection.

<a id="server-recovery"></a>
## Restore access and protect outstanding work

Ordinary restarts preserve claims, tasks and receipts. Check connectivity before considering a restore.

| Symptom | Action |
| --- | --- |
| Connection fails after a move | Verify host, channel, certificate, allowed IP and role. Search **Linked devices** by name or address. Use **Edit connection** or **Add connection**, then **Test connection**. Check for required Server updates. |
| A key was lost | Use **Replace key** on the existing device. Reconnect to the same board to preserve its identity and claims. |
| A computer was lost | Choose **Revoke access**. Reservations remain. Review the affected tickets with the operator. |
| The saved owner looks wrong | Stop competing edits, preserve pending requests and compare **Work overview** and the last accepted revision on each device. |
| Device request returns 401 or 403 | For 401 check the device credential and revocation. For 403 check team membership, board rights and project selection. |
| Synchronization reports 409, 423 or 503 | For 409 compare the edition, task revision and database generation before retrying. For 423 check the operator’s recovery hold. For 503 check **Server update**. |

**Update the site and launcher separately.** Schedule a maintenance window, preserve a backup and confirm the edition. In **Server update**, the designated operator can choose **Update server** for pending migrations or assets. On an enrolled Main Windows installation, choose **Check for updates** or **Retry check**, then **Update app** for the verified launcher installer. An unavailable check leaves the latest version unknown. Dev and Testing need matching installers. Reopen **Linked devices** after updating and verify that the existing Desktop can read its board.

### Operator recovery after database loss

Plan recovery before an outage. These are operator commands for installations with console access. Run each through the corresponding installation’s Artisan console, replacing the placeholders with verified local values. Keep all recovery files outside public folders and repositories.

| Where | Backup command | What to keep |
| --- | --- | --- |
| Server | `board:checkpoint export <new-checkpoint-file>` | An encrypted copy of shared records, grants, devices, receipts, selections and scans. Secure the original application key separately. |
| Each Desktop connection | `board:export-replica <connection-id> <new-replica-file>` | A **plain-text JSON** copy of acknowledged tasks and pending requests. Restrict access. Keep [local data and sources](06-operations.md#backup) separately. |

1. Stop all device work and take the former host offline. Keep it offline. Two active authorities can accept incompatible changes. Preserve current replicas from every affected connection before restoring.
2. On an empty Server installation with the original application key, use `board:checkpoint restore <checkpoint-file> --replicas=<replica-file> --previous-host-stopped --all-devices-stopped`. Repeat the `--replicas` option for each replica. The flags confirm steps the operator has already taken. Restore can merge newer verified tasks and refuses conflicting ownership or inconsistent versions. Investigate any conflict before continuing.
3. Restoration changes the database generation, called the epoch. Old device keys are revoked and assignment is frozen. Replace credentials for the existing device identities. Reconcile pending and uncertain requests manually. On each affected Desktop use `board:accept-recovery <connection-id> <new-epoch> <credential-file> --all-work-stopped`. Keep the replacement credential in a private file.
4. Verify acknowledged tasks, ownership and scan history across all devices. Only after every connection is reconciled, with the old host and all devices still stopped, can the Server operator use `board:checkpoint activate --previous-host-stopped --all-devices-stopped`. Restart synchronization and verify the first accepted change in **Work overview**.

If a selected board reports **Pairing changed during sync**, keep assignment frozen. Retain the replicas and seek support before continuing. Creating replacement boards can obscure the original ownership records.

---

[← Operations and recovery](06-operations.md) · [Guide home](../README.md) · [All topics](index.md) · [Community, profiles and extensions →](08-growth.md)
