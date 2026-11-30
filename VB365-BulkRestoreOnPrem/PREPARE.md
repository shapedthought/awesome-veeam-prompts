# Prepare on-premises targets before a bulk restore

Two pre-scripts to run before the [bulk restore script](README.md). A mailbox restore fails if the target mailbox does not exist, and a site restore with permissions fails or loses permissions if the target site collection or its users are missing. Run these first, check their output, and feed their results file to the restore script with `-PreparedTargets` so it only restores rows that are ready.

| | Pre-script 1: Exchange and AD | Pre-script 2: SharePoint |
| --- | --- | --- |
| **Runs on** | A domain-joined admin machine with the `ActiveDirectory` module and an Exchange Management Shell session (local or remote PowerShell) | A server in the target SharePoint farm, in the SharePoint Management Shell |
| **Does** | Creates missing AD users, mailbox-enables them, sets addresses, optionally lifts quotas for the restore, optionally creates the EWS throttling policy for the restore account | Checks web applications, managed paths, content databases and site collections, optionally creates missing site collections and adds the restore account as site collection admin |
| **Output** | Prepared targets CSV, revert file, transcript | Prepared targets CSV, revert file, transcript |

Run pre-script 1 first. SharePoint permissions restore resolves users against AD, so the users have to exist before pre-script 2 checks them.

| | |
| --- | --- |
| **Product** | Microsoft Exchange Server 2016, 2019 or Subscription Edition; SharePoint Server 2016, 2019 or Subscription Edition; Veeam Backup for Microsoft 365 8 |
| **Interface** | PowerShell: `ActiveDirectory` module, Exchange Management Shell, SharePoint Management Shell |
| **Output** | Two PowerShell scripts, CSV results, revert files |
| **Tested with** | Not yet. The cmdlet contracts below come from the Exchange and SharePoint cmdlet references but have not been checked against a live server for this prompt. The scripts check parameters with `Get-Command -Syntax` at startup and stop if one is missing. |
| **Author** | [@shapedthought](https://github.com/shapedthought) |

## Shared rules for both pre-scripts

Paste this block **with each** pre-script prompt.

```text
## Shared rules -- treat as ground truth

Modes: Plan (default, read-only), Apply, Revert.
  Plan   checks every row and writes the results CSV. Changes nothing.
  Apply  makes only the changes Plan reported, and asks me to type the
         number of changes first unless -Force is given.
  Revert reads the revert file written by Apply and undoes ONLY the
         temporary changes recorded there (quota changes, throttling
         policy, site collection admin grants). It never deletes users,
         mailboxes or site collections.

Idempotent: running Apply twice makes no further changes. An object that
already exists and matches is "Ready", not an error.

Never delete, disable, move or rename an existing user, mailbox, group,
site collection or content database. Never change an existing object
except in the specific ways the prompt allows, and record every change in
the revert file before making it.

Pin every AD and Exchange call to one domain controller (-Server for the
ActiveDirectory cmdlets, -DomainController for Exchange), given as a
parameter, so newly created objects are visible to the next call without
waiting for replication. SharePoint cmdlets take no domain controller
parameter: do not add one, and do not include it in the startup syntax
check below.

At startup, run Get-Command <cmdlet> -Syntax for every cmdlet the script
uses and STOP, printing the syntax, if a parameter it needs is missing.

Never write a password, credential object or secret to the console, the
transcript, a CSV or the revert file. Prompt for credentials with
Get-Credential.

Results CSV: one row per input row with every column of the input, plus
EffectiveTarget (Target, or Source when Target is blank, trimmed),
Action (None, Create, Update, Skip), Status (Ready, Planned, Created,
Updated, Conflict, Failed), Detail and Error. Write each row as it
finishes. Exit non-zero if any row is Conflict or Failed.

Status by mode: Ready means the target exists and needs no change, in
either mode. In Plan, every row that needs a create or an update is
Planned, never Created or Updated. Only Apply writes Created or Updated,
and only after the change has succeeded. The restore script treats
Ready, Created and Updated as restorable, so a Plan-mode CSV must never
contain the last two.

Windows PowerShell 5.1. No PowerShell-7-only syntax. Comment-based help
with examples in this order: Plan, Apply with -Limit 1, Apply, Revert.
```

## Pre-script 1: Exchange and AD

### Cmdlet contract

```text
## Exchange and AD cmdlet contract -- treat as ground truth

Active Directory (ActiveDirectory module)
  Get-ADUser -Filter / -Identity -Server <DC> -Properties ...
  New-ADUser -Name -SamAccountName -UserPrincipalName -GivenName -Surname
      -DisplayName -Path <OU DN> -AccountPassword <SecureString>
      -Enabled <Boolean> -ChangePasswordAtLogon <Boolean> -Server <DC>
  Get-ADForest (RootDomain, Domains and UPNSuffixes, to validate UPN
      suffixes). UPNSuffixes holds only the additional suffixes. The forest
      root domain and every domain's DNS name are valid suffixes too.
  Get-ADOrganizationalUnit -Identity <DN> -Server <DC>
  sAMAccountName is at most 20 characters and must be unique in the domain.

Exchange Management Shell
  Get-Recipient -Identity / -Filter -DomainController <DC>
      (RecipientTypeDetails tells UserMailbox, RemoteUserMailbox,
       MailUser, MailContact, User and so on apart)
  Get-Mailbox, Get-MailboxDatabase -Status
  Enable-Mailbox -Identity <user> [-Database <db>] [-Alias <alias>]
      [-PrimarySmtpAddress <address>] [-Archive] -DomainController <DC>
  Set-Mailbox -Identity -EmailAddresses @{Add="smtp:..","X500:.."}
      -EmailAddressPolicyEnabled <Boolean> -UseDatabaseQuotaDefaults <Boolean>
      -IssueWarningQuota -ProhibitSendQuota -ProhibitSendReceiveQuota
      -DomainController <DC>
  Get-ThrottlingPolicy, New-ThrottlingPolicy -Name -ThrottlingPolicyScope
      Regular -EwsMaxConcurrency <n>, Set-ThrottlingPolicyAssociation
      -Identity <account> -ThrottlingPolicy <name or $null>,
      Get-ThrottlingPolicyAssociation, Remove-ThrottlingPolicy
  Get-ManagementRoleAssignment -Role ApplicationImpersonation
      -GetEffectiveUsers  (read-only check, see the prompt)

Never call Disable-Mailbox, Remove-Mailbox, Remove-ADUser,
Disable-RemoteMailbox, New-MoveRequest, or any cmdlet that changes
GlobalThrottlingPolicy or role assignments.
```

### Prompt

```text
I need a PowerShell script that prepares on-premises Active Directory and
Exchange for a bulk mailbox restore from Veeam Backup for Microsoft 365.
Use the shared rules and the cmdlet contract I have pasted with this
prompt as ground truth.

Requirements:

1. Input: the same CSV the restore script uses (Workload, Source, Target,
   Folder), plus these columns for Mailbox rows: SamAccountName, GivenName,
   Surname, DisplayName, OU (distinguished name), Database (optional),
   LegacyExchangeDN (optional). Ignore Site rows. The target address is
   Target, or Source when Target is blank. Reject blank and duplicate
   targets, duplicate SamAccountNames, sAMAccountNames over 20 characters,
   UPN suffixes that are not valid in the forest, and OUs that do not
   exist, before doing anything else. Valid suffixes are the forest
   RootDomain, the DNS name of every domain in Get-ADForest Domains, and
   every entry in UPNSuffixes. Do not check against UPNSuffixes alone: it
   leaves out the default domain suffixes, so ordinary user@<domain> rows
   would be rejected.
2. Classify each row by what already exists, looking up the target address
   with Get-Recipient and the UPN and sAMAccountName with Get-ADUser. The
   classification only decides how the mailbox comes to exist. Every row
   that ends up with a mailbox (a, b or c) still goes through requirements
   4 to 6, and its final Status is Ready only if none of them needed a
   change. Otherwise it is Planned in Plan mode, and in Apply, once the
   changes succeed, Updated (or Created for b and c).
   a. UserMailbox with that primary SMTP address: the mailbox exists, no
      need to create it. Continue with requirements 4 to 6.
   b. AD user with that UPN and no mail recipient: Enable-Mailbox.
   c. Nothing: New-ADUser, then Enable-Mailbox.
   d. RemoteUserMailbox, MailUser or MailContact with that address:
      Conflict. In a hybrid org this means the mailbox lives in Exchange
      Online, and mailbox-enabling it on-premises creates a second,
      split mailbox. Say so in Detail and leave the decision to me.
   e. The address, UPN or sAMAccountName belongs to a different object
      than the others point at: Conflict, with both objects named.
3. New users: generate a random 24-character password with a
   cryptographic RNG, set ChangePasswordAtLogon, and create the account
   DISABLED unless -EnableNewAccounts is given. Never output the password.
   Tell me in the summary that passwords must be reset by the helpdesk.
4. Addresses: if the mailbox's primary SMTP address (after Enable-Mailbox,
   for new mailboxes) is not the target address, set it with -PrimarySmtpAddress and turn off
   the email address policy for that mailbox only, and record it. If
   LegacyExchangeDN is given, add it as an X500 proxy address so replies to
   old mail and cached autocomplete entries still deliver.
5. Archive: if -IncludeArchive is given, enable the archive for rows that
   the restore will restore archives for.
6. Quotas: with -LiftQuotasForRestore, set UseDatabaseQuotaDefaults to
   false and the three quotas to Unlimited on each target mailbox, after
   writing the previous values to the revert file. Revert mode puts them
   back. Without it, report each mailbox's effective ProhibitSendReceive
   quota in the results so I can compare it with the backed-up size.
7. Database: use the Database column if given and check it is mounted.
   Otherwise let Exchange choose. Print the number of new mailboxes per
   database in the plan.
8. Restore account: -RestoreAccount is the account the restore will use.
   a. Report whether it has the ApplicationImpersonation role (read-only
      check). If not, print the New-ManagementRoleAssignment command an
      Exchange admin would run, but do not run it.
   b. With -CreateThrottlingPolicy -EwsMaxConcurrency <1-100>, create a
      Regular-scope policy named VeeamRestore-<yyyyMMdd> with that
      EwsMaxConcurrency, associate it with the restore account, record the
      account's previous policy in the revert file, and print the value so
      I pass the same -EwsMaxConcurrency to the restore script. Revert puts
      the previous association back and removes the policy. Refuse values
      above 100 and Unlimited. Never touch GlobalThrottlingPolicy.
   c. Always print the restore account's effective EwsMaxConcurrency.
9. -Limit N processes only the first N rows that need a change, for a
   canary run.
10. Output: the results CSV doubles as the restore script's
   -PreparedTargets input. Status Ready, Created or Updated means the
   target can be restored to.

Before showing me the result, write Pester 5 tests with every AD and
Exchange cmdlet mocked, covering each classification in requirement 2,
the RemoteUserMailbox conflict, a duplicate sAMAccountName, a bad UPN
suffix, a UPN on the forest root domain (not in UPNSuffixes) accepted, an
existing mailbox that still gets its X500 address and quota change and
ends as Updated, Plan making no changes and writing Planned (never
Created or Updated) for rows that need a change, Apply run twice making no second change,
-LiftQuotasForRestore then Revert restoring the original quotas,
-EwsMaxConcurrency 101 refused, and no password in any output. Confirm
all tests pass.

(If your model cannot execute code, delete the paragraph above and run
those cases yourself.)
```

## Pre-script 2: SharePoint

### Cmdlet contract

```text
## SharePoint cmdlet contract -- treat as ground truth

Load with Add-PSSnapin Microsoft.SharePoint.PowerShell (2016, 2019) or
Import-Module SharePointServer (Subscription Edition). Try both.

  Get-SPWebApplication -Identity <url>
  Get-SPManagedPath -WebApplication <wa> [-Identity <path>]
  Get-SPContentDatabase -WebApplication <wa> / -Site <site>
      (MaximumSiteCount, WarningSiteCount, CurrentSiteCount, DiskSizeRequired)
  Get-SPSite -Identity <url> [-ErrorAction SilentlyContinue]
      (Owner, SecondaryContact, RootWeb.WebTemplate, RootWeb.Configuration,
       RootWeb.Language). The site's template ID in the same form as the
      CSV Template column (for example STS#0) is RootWeb.WebTemplate + "#" +
      RootWeb.Configuration. Compare that whole string, case-insensitive,
      never WebTemplate alone.
  New-SPSite -Url <url> -OwnerAlias <account> -Template <name#config>
      [-Language <lcid>] [-ContentDatabase <db>] [-SecondaryOwnerAlias]
  Get-SPUser -Web <url> [-Identity <login>] (IsSiteAdmin tells you whether
      a user is already a site collection administrator)
  New-SPUser -Web <url> -UserAlias <account> (adds the user to the site if
      Get-SPUser does not find it)
  Set-SPUser -Web <url> -Identity <login> -IsSiteCollectionAdmin <Boolean>
      (adds or removes ONE site collection administrator without touching
       the others)
  New-SPClaimsPrincipal -Identity <account> -IdentityType
      WindowsSamAccountName (to check a user resolves)

Site collections can have many site collection administrators but only
one primary and one secondary owner. Set-SPSite -OwnerAlias and
-SecondaryOwnerAlias REPLACE those owners. Never call Set-SPSite with
either of them on an existing site collection: to give the restore account
admin rights, use Set-SPUser -IsSiteCollectionAdmin.

Whether Veeam needs the target site collection to exist, and whether it
must use the same template as the backed-up site, is UNVERIFIED. The
script reports missing site collections and creates them only when asked.

Never call Remove-SPSite, Remove-SPContentDatabase, Dismount-
SPContentDatabase, Move-SPSite or any cmdlet that changes web
application, farm or service application settings.
```

### Prompt

```text
I need a PowerShell script, run on a SharePoint farm server, that prepares
on-premises SharePoint for a bulk site restore from Veeam Backup for
Microsoft 365. Use the shared rules and the SharePoint cmdlet contract I
have pasted with this prompt as ground truth.

Requirements:

1. Input: the same CSV the restore script uses, plus these columns for
   Site rows: Template (for example STS#0, the backed-up site's template),
   Language (LCID, optional), Owner (account), ContentDatabase (optional).
   Ignore Mailbox rows. The target URL is Target, or Source when Target is
   blank. Reject blank and duplicate targets and malformed URLs first.
2. For each target, check in order and stop at the first failure for that
   row: the web application exists; the managed path exists; the content
   database, if given, exists; the Owner resolves as a claims principal.
   Database capacity is checked for the whole run, not row by row: see
   requirement 6.
3. Classify. The classification only decides whether the site collection
   has to be created. It does not decide the final Status.
   a. Exists, and the template matches (WebTemplate#Configuration compared
      as a whole string, case-insensitive, with the Template column) and, if the row gives a Language,
      the language matches too: exists, no need to create it.
   b. Exists, but the template differs, or a Language is given and it
      differs: Conflict, naming both values, because restoring into a
      mismatched site is not something I want decided for me. A Conflict
      row gets no further changes.
   c. Missing: Planned for creation, created in Apply only when
      -CreateMissingSites is given, with New-SPSite using the Template,
      Language, Owner and ContentDatabase from the row. Without
      -CreateMissingSites, the row is Action Skip and Status Planned, with a
      Detail saying the restore may need the site to exist, and gets no
      further changes. Never mark a site that does not exist as Ready.
   Every site from a, and every site created from c, then goes through
   requirement 4. Its final Status is Ready only if requirement 4 needed
   no change. Otherwise, in Plan it is Planned, with the change Apply
   would make in Detail. In Apply, once the change succeeds, it is Updated
   for an existing site and Created for a site created in this run.
4. Restore account: with -RestoreAccount and -GrantRestoreAccountAdmin,
   make it an additional site collection administrator on each target
   where Get-SPUser does not already show it with IsSiteAdmin true: add it
   with New-SPUser if it is not in the site, then Set-SPUser
   -IsSiteCollectionAdmin $true. Do not change the primary or secondary
   owner, and do not touch any other administrator. Record in the revert
   file only the sites where the script made it an admin. Revert sets
   -IsSiteCollectionAdmin $false on exactly those sites and nowhere else,
   so an account that was already an admin stays one. Without the switch,
   report which targets it is not an admin on.
5. Users: with -UsersCsv (a list of accounts whose permissions the restore
   must keep), check each one resolves as a claims principal and report
   the ones that do not. Apart from the restore account in requirement 4,
   do not create or change users in SharePoint.
   Remind me in the summary that AD users come from pre-script 1.
6. Capacity and sizes: before Apply creates anything, count the sites this
   run will create in each content database named in the ContentDatabase
   column, and check CurrentSiteCount plus that count against
   MaximumSiteCount (and warn against WarningSiteCount). If a database
   cannot take all of its new sites, mark every row planned for it as
   Conflict in Plan, and refuse to start Apply, rather than failing part
   way through. For rows with no ContentDatabase, SharePoint picks the
   database, so check the total free site slots across the web
   application's online content databases against the number of such new
   sites. Re-read the counts just before each New-SPSite and stop
   creating sites if one is now full. Also print, per content database,
   the current size and the number of sites that will land in it, and
   warn when a database will be over 200 GB, Microsoft's general guidance
   for content databases.
7. -Limit N for a canary run, as in the shared rules.
8. Output: the results CSV doubles as the restore script's
   -PreparedTargets input.

Before showing me the result, write Pester 5 tests with every SharePoint
cmdlet mocked, covering: an existing matching site; an existing matching
site where the restore account is not yet an admin, which gets the grant
and ends as Updated; a template mismatch; a matching template with a
different language (Conflict);
a missing site with and without -CreateMissingSites (without it, Status
Planned, never Ready); a template given as sts#0 matching a site with
WebTemplate STS and Configuration 0, and STS#0 not matching STS#1; three
new sites for a content database with two free slots refused before any
are created; a missing managed
path; a full content database; an owner that does not resolve;
-GrantRestoreAccountAdmin then Revert, with the primary and secondary
owners unchanged throughout and a site where the restore account was
already an admin left that way after Revert; Plan making no changes and
writing Planned (never Created or Updated) for rows that need a change; Apply run
twice making no second change. Confirm all tests pass.

(If your model cannot execute code, delete the paragraph above and run
those cases yourself.)
```

## Notes

* **Run order: pre-script 1 Plan, Apply; pre-script 2 Plan, Apply; restore script Plan with `-PreparedTargets` for both results files; canary restore; full restore; then Revert on both pre-scripts.** Revert lifts the temporary quota, throttling and admin changes. It never removes the users, mailboxes or sites that were created.
* **Recreated users are new security principals.** A user recreated in AD gets a new SID and object GUID. Mailbox folder permissions, delegates, Send As and SharePoint permissions that point at the old account do not carry over. Restoring the AD objects themselves (from a domain controller backup or the AD recycle bin) keeps them, and is worth checking first if the users were deleted rather than never existed.
* **Hybrid organizations.** If the users still have Exchange Online mailboxes, they show as `RemoteUserMailbox` on-premises and pre-script 1 reports a conflict. Moving them back on-premises (an offboarding move) or deciding to disable the remote mailbox is a migration decision, not a restore step, so the script stops there.
* The X500 address matters when the target mailbox is new. Without the old `LegacyExchangeDN` as an X500 proxy, replies to restored mail and cached Outlook autocomplete entries bounce. Take it from the source organization if you still have it. VB365 backups do not obviously expose it.
* A new mailbox is not fully created in the mailbox database until it is first accessed. The canary restore confirms that the first EWS restore initializes it. If it does not, log on to one new mailbox, or send it a message, and try again.
* New accounts are created disabled with a random password nobody sees, so nobody can sign in to a half-restored mailbox. Enable them and reset passwords once the restore is checked.
* Large restores can fill transaction log volumes fast. Check free space on the log and database volumes, and that log truncation (backup or circular logging) will keep up.
* Models tend to get these wrong: calling `Enable-Mailbox` on a user who already has a remote mailbox, editing `GlobalThrottlingPolicy`, granting `ApplicationImpersonation` themselves, printing the generated password, creating site collections with a default template, using `Set-SPSite -SecondaryOwnerAlias` to grant admin rights (it replaces the real secondary owner), validating UPN suffixes against `UPNSuffixes` alone, skipping the address and quota steps for mailboxes that already exist, and not pinning a domain controller (so the next call cannot see the user it just created).

## Disclaimer

See the [read this first](../README.md#%EF%B8%8F-read-this-first) section in the root README. These prompts are a starting point, not a finished solution. The scripts they produce create accounts and mailboxes and change quotas, throttling policies and site permissions in production. Review and test all generated output, and run Plan mode and a one-row canary first.
