# Bulk restore mailboxes and sites to on-premises Exchange and SharePoint

Generates a script that restores many mailboxes to an on-premises Microsoft Exchange organization, and many sites to an on-premises SharePoint farm, from Veeam Backup for Microsoft 365 backups. It runs restores in parallel, but keeps the number of Exchange restores in flight under the Exchange Web Services (EWS) concurrency budget of the restore account, so the run is not throttled into a stream of `ErrorExceededConnectionCount` failures.

Typical uses: recovering a large group of mailboxes after a ransomware event or a bad migration batch, moving data back from Exchange Online to Exchange Server, or reseeding a rebuilt on-premises farm.

| | |
| --- | --- |
| **Product** | Veeam Backup for Microsoft 365 8 (8.6 at time of writing) |
| **Interface** | Variant A: PowerShell 7.4.2 or later (`Veeam.Archiver.PowerShell` and the Veeam Explorers cmdlets). Variant B: REST API v8 |
| **Output** | PowerShell script (A) or Python script (B), CSV results file, log |
| **Tested with** | Not yet. The cmdlet contract was checked against the Veeam Explorers PowerShell reference and the REST API v8 reference (pages dated 2026-08-21). Generate the script and run it against a lab before trusting it. |
| **Author** | [@shapedthought](https://github.com/shapedthought) |

**Before the restore, prepare the targets.** Target mailboxes and site collections must exist first. The two pre-scripts in [PREPARE.md](PREPARE.md) create missing AD users and mailboxes, check or create site collections, and can set up the restore account's throttling policy. Their results files are passed to the restore script with `-PreparedTargets`.

There are two blocks to paste, in this order:

1. The contract for your variant: the [cmdlet contract](#variant-a-cmdlet-contract) for PowerShell, or the [REST contract](#variant-b-rest-contract) for the API. It pins what is documented and lists what is not, so the model checks it at run time instead of inventing it.
2. The [prompt](#prompt) itself. It is shared by both variants. Delete the paragraph for the variant you are not using.

## Why concurrency is the hard part

Restores to on-premises Exchange go through EWS, using the one account you give the restore. Exchange limits how many EWS connections a single account can hold open at once with the `EWSMaxConcurrency` throttling policy setting. The default is 27 on Exchange 2013 and later. Every parallel restore shares that one budget, so a script that starts 50 restores at once does not go 50 times faster: most of them fail or stall on throttling errors.

* Each restore can open more than one EWS connection. How many Veeam opens per restore is not documented. So 27 parallel restores is not a safe setting even with the default policy. Start low and ramp up.
* The limit can be raised for the restore account only, with a dedicated throttling policy. This prompt treats 100 as the ceiling and the script refuses anything higher. Do not edit `GlobalThrottlingPolicy`, and remove the custom policy when the restore is finished.
* SharePoint restores do not use EWS, so the EWS limit does not apply to them. They put load on the SharePoint farm and its SQL Server instead, so they get their own, lower, concurrency setting.

To raise the limit for the restore account (Exchange Management Shell, run by an Exchange admin, not by the generated script):

```powershell
New-ThrottlingPolicy -Name "VeeamRestore" -ThrottlingPolicyScope Regular -EwsMaxConcurrency 60
Set-ThrottlingPolicyAssociation -Identity "svc-veeam-restore" -ThrottlingPolicy "VeeamRestore"
# After the restore
Set-ThrottlingPolicyAssociation -Identity "svc-veeam-restore" -ThrottlingPolicy $null
Remove-ThrottlingPolicy -Identity "VeeamRestore"
```

Policy changes can take a while to apply. Wait or restart the EWS app pool on the Client Access servers before the run, and confirm with `Get-ThrottlingPolicyAssociation`.

## Variant A: cmdlet contract

Paste this block **together with** the prompt if you want PowerShell.

```text
## Cmdlet contract -- treat as ground truth

Checked against the Veeam Backup for Microsoft 365 8 Veeam Explorers
PowerShell reference. Requires PowerShell 7.4.2 or later. Use exactly these parameter sets. Do NOT invent
parameters, and do NOT guess anything marked UNVERIFIED below.

Restore sessions (one per worker, see the prompt)
  Start-VBOExchangeItemRestoreSession [-LatestState] [-Job <IVBOJob>]
      [-Organization <IVBOOrganization>] [-ShowDeleted] [-ShowAllVersions]
      [-Reason <String>]
  Start-VBOExchangeItemRestoreSession -RestorePoint <IVBORestorePoint>
      [-Job <IVBOJob>] [-Organization <IVBOOrganization>] [-Reason <String>]
  Start-VBOExchangeItemRestoreSession -Server <String> -Credential <PSCredential>
      [-Port <Int32>] [-SkipCertificateCheck] [-Reason <String>]
      (Remote set: run from a machine other than the VB365 server.)
  Returns a VBOExchangeRestoreSession. Close it with
  Stop-VBOExchangeItemRestoreSession.
  Start-VBOSharePointItemRestoreSession works the same way for SharePoint
  (default remote port 9194). Close it with
  Stop-VBOSharePointItemRestoreSession.
  How many restore sessions VB365 allows at once is UNDOCUMENTED.

Finding objects inside a session
  Get-VEXDatabase, Get-VEXMailbox (Exchange)
  Get-VESPOrganization, Get-VESPSite (SharePoint)
  Their parameter names (-Session, -Database, -Organization, -Name) are
  UNVERIFIED for VB365 restore sessions. At startup, run
  Get-Command <cmdlet> -Syntax for each one, check the parameters you plan
  to use exist, and STOP with the printed syntax if they do not.
  Property names on VEXMailbox (email, display name, archive flag) and on
  VESPSite (URL, title) are UNVERIFIED. Discover them with Get-Member on the
  first object and STOP if there is no single clear email or URL property.

Restore-VEXItem   (writes into the production mailbox)
  One mailbox:
    Restore-VEXItem -Mailbox <VEXMailbox> [-Server <String>]
        [-TargetMailbox <String>] [-Credential <PSCredential>]
        [-ToFolder <String>] [-RestoreChangedItem] [-RestoreDeletedItem]
        [-MarkAsUnread] [-Force] [-ExcludeDrafts] [-ExcludeDeletedItems]
        [-ExcludeInPlaceHoldItems] [-ExcludeLitigationHoldItems]
  Many mailboxes in one call (do NOT use, see the prompt):
    Restore-VEXItem -MultipleMailboxes <VEXMailbox[]> [-SkipUnresolvedMailboxes]
        [-Domain <String>] [-Server <String>] [-Credential <PSCredential>] ...
  -Mailbox takes exactly ONE VEXMailbox. Never pass an array to it.
  -Server is the DNS name or IP of the Exchange server with the Client Access
  role. -Credential is the account used to connect to it. If -Credential is
  omitted the logged-on Windows account is used: never rely on that.
  -TargetMailbox is username@domain. If omitted, the restore goes to the
  same mailbox on the production server.
  Returns VEXRestoreResult[]. Its property names (created, merged, failed,
  skipped counts) are UNVERIFIED. Discover with Get-Member.
  Whether one restore session supports several Restore-VEXItem calls at the
  same time is UNDOCUMENTED. How many EWS connections one call opens is
  UNDOCUMENTED.
  Note: for restores from Veeam Backup & Replication backups the docs require
  the machine running Veeam Explorer to be in the same domain as the target
  Exchange server. Treat the same requirement as likely for VB365 backups.

Restore-VESPItem   (writes into the production farm)
  Restore-VESPItem [-Site] <VESPSite> [-RestoreSubsites] [[-SiteURL] <String>]
      [-Credential <PSCredential>] [-RestorePermissions]
      [-SkipPermissionNotificationSending] [-RestoreChangedItems]
      [-RestoreDeletedItems] [-RestoreListViews]
  -Site takes exactly ONE VESPSite.
  -SiteURL is the target. If omitted, the site goes back to its original
  location.
  If -Credential is omitted the logged-on Windows account is used: never
  rely on that.
  Returns VESPRestoreResult[]. Property names are UNVERIFIED.

Never call any Remove-, Set-, New-, Enable- or Disable- cmdlet, and never
change Exchange throttling policies or VB365 settings from the script.
```

## Variant B: REST contract

Paste this block **together with** the prompt if you want the REST API.

```text
## REST contract -- treat as ground truth

Checked against the Veeam Backup for Microsoft 365 REST API v8 reference.
Base URL: https://<vb365-server>:4443/v8. Paths below are VERIFIED unless
marked UNVERIFIED. For UNVERIFIED paths, read the OpenAPI document the
operator passes with --openapi (downloadable from the REST reference page)
and STOP if the path or body property is not in it. Never guess.

Auth: POST /v8/Token (UNVERIFIED shape, check the OpenAPI document).
Bearer token on every call. Refresh before it expires.

Restore session:
  "Create Restore Session for Organization by Organization ID"
  path UNVERIFIED, body includes type (Vex for Exchange, Vesp for
  SharePoint), a point in time, and a reason.
  GET  /v8/RestoreSessions/{restoreSessionId}                      VERIFIED
  "Stop Restore Session", POST, path UNVERIFIED.
  GET  /v8/RestoreSessions/{restoreSessionId}/events               (name
  "Get Restore Session Events", exact path UNVERIFIED)

Mailboxes:
  GET  /v8/RestoreSessions/{restoreSessionId}/organization/mailboxes
       paged with offset and limit (default 30, max 10000). Results have
       id, name, email, isArchive, isPublic.
  POST /v8/RestoreSessions/{restoreSessionId}/organization/mailboxes/{mailboxId}/restoreTo
       body: mailbox (target email), casServer, folder, userName,
       userPassword, changedItems, deletedItems, markRestoredAsUnread,
       excludeDrafts, excludeDeletedItems, excludeInPlaceHoldItems,
       excludeLitigationHoldItems.
  POST /v8/RestoreSessions/{restoreSessionId}/organization/mailboxes/restore
       (bulk) body: mailboxes[], domainName, onPremisesUserName,
       onPremisesUserPassword, changedItems, deletedItems,
       markRestoredAsUnread, skipUnresolved, the four exclude flags.
       No casServer in the bulk body. Do NOT use it, see the prompt.
  Since VB365 8.3 (KB4809), both endpoints above, and the folder and item
  restoreTo endpoints, require at least one of changedItems or
  deletedItems to be true. A request with both false is rejected.
  Restore calls return 200 with only a sessionId. They are asynchronous:
  progress and per-mailbox results come from the restore session events.
  Event property names are UNVERIFIED.

Sites:
  GET  /v8/RestoreSessions/{restoreSessionId}/Organization/Sites
       paged, with parentId (a site ID for subsites, or root). Results have
       id, name, url.
  "Restore SharePoint Site to Original Location" and "Restore SharePoint
  Site to Another Location", POST, paths and bodies UNVERIFIED.

Never call any DELETE endpoint, and never call any endpoint that changes
jobs, repositories, organizations or server settings.
```

## Prompt

```text
I need a script that restores a list of mailboxes to an on-premises
Microsoft Exchange organization and a list of sites to an on-premises
SharePoint farm, from Veeam Backup for Microsoft 365 8 backups. Use the
contract block I have pasted alongside this prompt as ground truth for every
cmdlet, endpoint, parameter and property.

Reference docs:
https://helpcenter.veeam.com/docs/vbo365/explorers_powershell/restore-vexitem.html
https://helpcenter.veeam.com/docs/vbo365/explorers_powershell/restore-vespitem.html
https://helpcenter.veeam.com/references/vbo365/8/rest/tag/ExchangeMailbox
https://learn.microsoft.com/en-us/exchange/client-developer/exchange-web-services/ews-throttling-in-exchange

[Variant A, PowerShell] Target PowerShell 7.4.2 or later, which VB365 8
requires for its PowerShell modules, on the VB365 server or a
domain-joined machine with the VB365 PowerShell toolkit and the Veeam
Explorers installed. Add #Requires -Version 7.4 and check
$PSVersionTable.PSVersion is at least 7.4.2 at startup. Do not try to
support Windows PowerShell 5.1: the Veeam modules do not load there. Use a
runspace pool or ForEach-Object -Parallel with -ThrottleLimit for
parallelism, and import the Veeam modules inside every runspace.

[Variant B, REST] Python 3.10+, standard library plus requests. Use a
thread pool. CLI with argparse. Verify TLS by default, with a --ca-bundle
option and an explicit --insecure flag that prints a warning.

The overriding design goals: never write into a mailbox or site that was
not explicitly listed, and never run more Exchange restores at once than
the operator has said the EWS budget allows.

Requirements:

1. Modes: Plan (default, read-only) and Restore. Plan resolves every row,
   checks every target, prints the work plan and the concurrency settings,
   and writes the results file without restoring anything. Only Restore
   writes data.
2. Input: a CSV with columns Workload (Mailbox or Site), Source (mailbox
   email/UPN, or site URL), Target (optional target mailbox
   username@domain, or target site URL; blank means original location) and
   Folder (optional, mailboxes only: a folder to restore into). Trim
   values. Reject blank, duplicate and unknown-Workload rows, and report
   them before doing anything else. Two rows writing to the same target is
   an error. -PreparedTargets takes one or more results CSVs from the
   preparation scripts. When it is given, a row is restored only if its
   effective target appears there with Status Ready, Created or Updated.
   The effective target is Target, or Source when Target is blank, trimmed.
   Compare it, case-insensitive and for the same Workload, with the
   EffectiveTarget column the preparation scripts write. Never join on the
   raw Target column: original-location rows have it blank. If an
   EffectiveTarget column is missing, stop with a message saying the file
   is not a preparation results file. Every other row is Skipped with the
   preparation status in the error column. Warn,
   in Plan and Restore, when -PreparedTargets is not given.
3. Restore point: -PointInTime (a date and time) or latest by default.
   Print the restore point actually used in the plan.
4. Resolving sources: match each Source against the backed-up data with an
   exact, case-insensitive comparison on the email or URL property. The
   property name is UNVERIFIED: find it with Get-Member (Variant A) or from
   the first page of results (Variant B), and STOP with the available
   property names if there is no single clear match, so I can pass the
   right one with -MatchProperty. Zero matches is "not found" for that row.
   More than one match is an error for that row, never a guess. Archive
   mailboxes are out of scope unless -IncludeArchive is given. Never match
   on display name.
5. Exchange target: -ExchangeServer (FQDN of a server with the Client
   Access role). SharePoint target: -SharePointCredential is separate from
   -ExchangeCredential. Prompt for credentials at run time (Get-Credential,
   or getpass and environment variables in Variant B). Never write a
   password to the log, the transcript, the results file or the console,
   and never accept one on the command line in plain text.
6. Restore options: switches passed straight through for RestoreChanged,
   RestoreDeleted, MarkAsUnread, ExcludeDrafts, ExcludeDeletedItems,
   ExcludeInPlaceHoldItems, ExcludeLitigationHoldItems, and for sites
   RestorePermissions, RestoreSubsites, RestoreListViews,
   SkipPermissionNotificationSending. Print the effective options in the
   plan. Do not add options I did not ask for. Variant B only: since
   VB365 8.3 the mailbox restore endpoints reject a request unless
   changedItems or deletedItems is true. If there are Mailbox rows and
   neither RestoreChanged nor RestoreDeleted is given, stop before Plan
   with a message that says so and asks me to choose. Do not pick one for
   me.
7. Concurrency, the core of this script:
   a. -EwsMaxConcurrency is required for any Mailbox rows. It is the
      EWSMaxConcurrency value of the throttling policy that applies to the
      Exchange restore account (27 by default on Exchange 2013 and later).
      Accept 1 to 100. Refuse anything higher with a message explaining
      why, and refuse "Unlimited".
   b. -ExchangeWorkers sets how many mailbox restores run at once. Default
      4. Refuse a value greater than -EwsMaxConcurrency. Warn, and require
      -AcceptConcurrencyRisk, if it is more than half of it, because one
      restore can open several EWS connections and the operator's own
      Outlook or EWS sessions on the same account also count.
   c. -SharePointWorkers sets how many site restores run at once. Default
      2, maximum 8. SharePoint rows never count against the EWS budget.
   d. Each worker opens its own restore session at start, reuses it for
      every row it takes, and closes it in a finally block, so sessions
      are never left open after a crash or Ctrl+C. Do not run several
      restores in parallel inside one restore session, and do not use the
      multiple-mailbox or bulk restore call: I need a result per row, and
      I need to control how many run at once.
   e. Throttling: treat an error as throttling if its message contains
      ErrorExceededConnectionCount, ErrorServerBusy, "throttling budget",
      "concurrent connections" or HTTP 503 (put these in one list near the
      top of the script so I can add to it). On throttling, put the row
      back in the queue with exponential backoff and jitter (start 30 s,
      cap 10 min, -MaxRetries default 5). If three or more rows hit
      throttling within five minutes, stop handing out new Exchange rows
      for a cool-down period, reduce the Exchange workers by one (never
      below 1), and log that the budget is being hit. Never increase the
      worker count on your own.
   f. A non-throttling error fails that row only. Record it and carry on.
8. Restore safeguards: Restore mode requires typing the exact number of
   rows to be restored at a prompt, unless -Force is given. Support -Limit
   N to process only the first N resolved rows, so a canary run is the
   obvious first step. Support -ResumeFrom <previous results CSV> to skip
   rows that already succeeded, and print how many were skipped.
9. Results: one row per input row with Workload, Source, Target, resolved
   object, restore point, worker, start and end time, duration, attempts,
   throttled count, status (Planned, NotFound, Ambiguous, Succeeded,
   Failed, Skipped) and error. A row that runs out of retries on
   throttling is Failed, with "Throttled: retries exhausted" in the error
   column and the throttled count showing how often it was hit. There is
   no separate Throttled status. Add the counts from the restore
   result object if they exist (discover with Get-Member or from the
   events). Write each row as it finishes, not at the end, so a killed run
   still leaves a usable file.
10. Progress: print a line every 60 seconds with rows done, in flight,
    queued and failed, current Exchange workers, and throttling events in
    the last five minutes.
11. Exit code. Record why each Skipped row was skipped in the error
    column (ResumedAlreadySucceeded, or the preparation status). Then:
    0 when every row is Planned (in Plan mode), Succeeded, or skipped
    because -ResumeFrom showed it already succeeded.
    1 when any row Failed, was NotFound or Ambiguous, or ran out of
    retries.
    2 when nothing failed but some rows were skipped because
    -PreparedTargets did not mark their target ready, so they were not
    restored.
12. Logging: Start-Transcript (Variant A) or a log file (Variant B) next to
    the results file, timestamped.
13. Help: comment-based help (Variant A) or --help text (Variant B) with
    examples in this order: Plan run, canary Restore with -Limit 1 and
    -ExchangeWorkers 1, Restore with -ResumeFrom, full Restore.

Before showing me the result, write tests with every Veeam cmdlet or HTTP
call mocked (Pester 5 for Variant A, pytest for Variant B), covering: a
mailbox found and restored; a mailbox not found; two backed-up mailboxes
with the same email; the email property missing from the mocked object;
-ExchangeWorkers greater than -EwsMaxConcurrency refused;
-EwsMaxConcurrency 101 refused; a throttling error that succeeds on retry; a row that runs out of
retries on throttling recorded as Failed and the run exiting 1; an
original-location row (blank Target) matched to its preparation result
by Source;
three throttling errors in a row reducing the worker count; one row
failing while the others succeed; -Limit 1; -ResumeFrom skipping succeeded
rows; -PreparedTargets skipping a row whose target is Conflict; Variant B
stopping when neither RestoreChanged nor RestoreDeleted is given; Plan mode making no restore call and exiting 0; exit code 2 when
the only problem is a row skipped by -PreparedTargets; no password appearing in any
output. Confirm all tests pass. Do not test against a real server: I will
run Plan and a canary against one myself.

(If your model cannot execute code, delete the paragraph above and run
those cases yourself.)
```

## Notes

* Run the [preparation scripts](PREPARE.md) first, and their Revert mode after the restore is checked.
* **Run in this order: Plan, then a canary Restore with `-Limit 1 -ExchangeWorkers 1` on a test mailbox, check it in Outlook, then ramp up.** Raise `-ExchangeWorkers` a step at a time (1, 2, 4, 8) and watch the throttling count in the progress line. Stop raising it when throttling events appear or throughput stops improving.
* Restores write into production mailboxes and sites. Restoring changed items adds item versions, so a second run over the same mailbox can create duplicates. Use `-ResumeFrom` after an interrupted run rather than rerunning the whole list.
* The restore account needs the permissions listed in the [Veeam Explorers required permissions](https://helpcenter.veeam.com/docs/vbo365/explorers/vex_required_permissions.html) page for on-premises Exchange and SharePoint. A dedicated service account keeps its EWS budget separate from anyone's interactive sessions.
* The throttling policy applies per account. Anything else using the same account at the same time, including the Veeam Explorer console, eats into the same budget.
* Raising `EWSMaxConcurrency` moves the bottleneck rather than removing it: the Client Access servers, mailbox database disks and the VB365 proxy all take more load. Run large restores outside business hours and watch the Exchange servers.
* Check that the target Exchange and SharePoint versions are supported by your VB365 build. The VB365 8.6 release notes say support for Exchange 2016 and 2019 and SharePoint 2016 and 2019 is dropped in the next release.
* Restoring from Exchange Online backups into Exchange Server needs a Target column for every row where the on-premises address differs from the backed-up one.
* What is not confirmed on a live server: the parameters of `Get-VEXMailbox`, `Get-VESPSite` and their organization/database cmdlets in a VB365 session; the property names on mailbox, site and restore result objects; how many restore sessions VB365 allows at once; whether one restore session copes with parallel restores; how many EWS connections one mailbox restore opens; and, for Variant B, the token, restore session, stop, events and site restore paths. The prompt makes the script discover or check these and stop if they are missing.
* Models tend to get these wrong: writing Variant A for Windows PowerShell 5.1, sending a Variant B mailbox restore with both `changedItems` and `deletedItems` false, passing an array to `-Mailbox`, using the multiple-mailbox or bulk restore call "for speed", sharing one restore session across runspaces, forgetting to import the Veeam modules inside each runspace, leaving sessions open after an error, setting `-ExchangeWorkers` to 27 because that is the policy value, retrying throttling errors immediately with no backoff, and logging the credential object. Check for each of these in the output.

## Disclaimer

See the [read this first](../README.md#%EF%B8%8F-read-this-first) section in the root README. This prompt is a starting point, not a finished solution. The script it produces writes data into production Exchange mailboxes and SharePoint sites. Review and test all generated output, and run it in Plan mode and with a one-row canary first, before running it against production.
