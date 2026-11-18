# Email Security Checklist — Starter Guide

A starter guide to the email security checks a small office
works through: who can send mail as the office domain, how
inbound mail is filtered, which accounts are protected, and
what staff are taught to watch for. This guide explains the
shape of the work and the checks to run. All examples are
fictional samples for learning. This template does not describe
any real organisation, real systems, or production use.

## What an email security checklist is for

Email is the most common way an attacker reaches a small
office: a forged sender, a malicious attachment, a password
reset link that leads somewhere else, or a mailbox left open
after someone leaves. The checklist keeps one row per control
so the four kinds of failure — a missing sender check, an
unfiltered message, an unprotected account, and an untrained
user — are visible before they become an incident. The script
in this repo, `scripts/email-checklist-summary.py`, is a
starter example of how to read that checklist: it prints the
counts by status and by category, the completion percentage,
the overdue checks, the checks due within 14 and 30 days, and
the high-priority checks that are not done yet.

## The checklist shape

The script expects a CSV with these columns:

| Column | Meaning | Example (fictional) |
|--------|---------|---------------------|
| check_id | A short stable id, E01, E02, ... | E04 |
| control | The check, in plain words | Publish a DMARC policy (p=quarantine) |
| category | Authentication, Anti-phishing, Mail flow, Account hygiene, or Awareness | Mail flow |
| priority | High, Medium, or Low | High |
| status | Done, In progress, Not started, or Not applicable | In progress |
| owner | Who is responsible (sample names only) | Sample owner - IT lead |
| due_date | When it should be done, YYYY-MM-DD | 2026-11-30 |
| note | A short human note (optional) | Sample item - move to p=reject after 30 days of reports |

Keep the shape fixed: same column names, same order, one row
per check, unique check ids, and only the four exact status
values and three exact priority values — the script rejects
anything else so a typo cannot silently become a "Done" check.

## The five categories

1. **Authentication** — proving mail is really from your
   domain and that sensitive mail is protected. SPF lists the
   senders allowed to use the domain, DKIM signs outbound
   mail, and DMARC tells receiving servers what to do with
   mail that fails either check. In the sample, SPF and DKIM
   are done and DMARC is in progress at p=quarantine.
2. **Anti-phishing** — stopping the bad mail before it
   reaches a mailbox: spam and malware filtering on every
   mailbox, and blocking executable attachments at the
   gateway. A filter that only covers some mailboxes is a
   hole, not a control.
3. **Mail flow** — the domain itself: the records above, plus
   checking the domain against public blocklists each month.
   A domain on a blocklist means other offices quietly drop
   your mail.
4. **Account hygiene** — the mailboxes themselves: MFA on
   every mailbox, legacy protocols with basic auth turned
   off, forwarding and delegation rules reviewed, storage
   and retention limits set, and mailboxes of staff who left
   removed within one working day.
5. **Awareness** — the people: new joiners trained on
   spotting phishing mail as part of induction, and a phishing
   simulation for all staff once a quarter. A control that
   nobody understands is a control that gets clicked through.

## The four statuses

1. **Done** — the control is on and verified in the mail
   admin console, not just written down. Re-check it on the
   next review: settings drift.
2. **In progress** — started but not finished. In the sample,
   DMARC is in progress: the policy is published at
   p=quarantine and moves to p=reject after 30 days of
   reports.
3. **Not started** — still to do. High-priority items in this
   state are the first work in the list, in due-date order.
4. **Not applicable** — the control does not apply to this
   office. Use it sparingly and write why in the note column;
   "Not applicable" with no reason is a check that was
   skipped, not a check that was decided.

## Working the list

1. **Copy the sample CSV** and replace the sample rows with
   your own checks for your own mail system. Never put real
   domain names, real mailbox names, or credentials in the
   file.
2. **Run the script** to see where the list stands:
   `python3 scripts/email-checklist-summary.py email-security-checklist.csv`
   Add `--as-of YYYY-MM-DD` to check the due dates from a
   different reference date.
3. **Do the high-priority open checks first.** The script lists
   them separately, in due-date order. In the sample, four
   high-priority checks are still open: DMARC (E04), blocking
   executable attachments (E06), disabling legacy protocols
   (E10), and removing leavers' mailboxes (E14).
4. **Clear the overdue list.** Any check past its due date and
   not done is a finding. Either do it, or move the date with
   a written reason — never just delete the row.
5. **Review monthly.** Mail settings change fast: people join
   and leave, vendors change, new phishing tricks appear.
   Re-run the script each month and add or retire rows as the
   checks change.

## Checks that catch real mistakes

- **Status spelling.** Only `Done`, `In progress`,
  `Not started`, and `Not applicable` are accepted. The script
  stops on anything else, so a typo like "done" or "In
  Progress" is caught instead of silently counted as nothing.
- **Check ids must be unique.** The script stops on a
  duplicate id, so two rows can never be confused for one.
- **Dates must be real dates.** The due date must be a valid
  `YYYY-MM-DD` date. The script stops on anything else, so a
  mistyped month cannot hide a deadline.
- **Two cuts must agree.** The counts by status must add up
  to the same total as the number of rows. In the sample data:
  Done 7 + In progress 4 + Not started 3 + Not applicable 0
  = 14, and there are 14 rows. If the two disagree, a row is
  miscategorised or missing.
- **Verify, do not assume.** Open the mail admin console and
  confirm each control: the SPF record in DNS, the DKIM key,
  the DMARC policy, the filter rules, the MFA enrolment list.
  A tick in a checklist is not a test.

## What this template does not do

- It does not change any mail setting — it only tracks them.
  Every change is done by hand, in your own mail admin
  console, by someone with the right access.
- It does not store passwords, mail credentials, or API keys.
  Those belong in your organisation's own secure store, never
  in a repo.
- It does not prove a domain is safe. SPF, DKIM, and DMARC
  help receiving servers judge your mail; they do not stop a
  determined attacker, and they say nothing about the mail
  your staff receive from outside.

## Sample / Demo notice

All controls, dates, and owners in this repo are fictional
samples for learning. The diagram in `docs/diagram.png` is a
locally generated illustration labelled "Sample / Demo" — it is
not a screenshot of a real system, and this template does not
claim any production use.
