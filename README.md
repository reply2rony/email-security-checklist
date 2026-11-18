# Email Security Checklist

A starter learning template for working through the email
security checks a small office should have in place: sender
authentication for the office domain, inbound filtering,
mailbox and account hygiene, and what staff are taught to
watch for. It comes with a starter script that summarises the
checklist and flags the checks that need attention. It is a
learning template with fictional sample data only. It is not
a production tool, it makes no claim about any real
organisation, and it contains no real company data and no
invented metrics.

## What it is

- `docs/email-security-guide.md` — the guide: what an email
  security checklist is for, the five categories, the four
  statuses, how to work the list, and the checks that catch
  real mistakes.
- `email-security-checklist.csv` — a small fictional sample
  checklist: 14 made-up checks across five categories, so you
  can run the script and see the shape of the output.
- `scripts/email-checklist-summary.py` — a starter Python
  script that reads a CSV in the sample shape and prints the
  counts by status and by category, the completion
  percentage, the overdue checks, the checks due within 14
  and 30 days, and the high-priority checks that are not done
  yet. Labelled a starter learning template; it is not a
  production tool.

## How to use

1. Read `docs/email-security-guide.md` first — it explains the
   categories and how to work the list in order.
2. Run the script on the sample data:

```bash
python3 scripts/email-checklist-summary.py email-security-checklist.csv --as-of 2026-11-18
```

3. Copy the sample CSV, replace the sample rows with your own
   checks for your own mail system, and re-run the script to
   see your own overdue and upcoming checks. Never put real
   domain names, real mailbox names, or credentials in the
   file.
4. Do the high-priority open checks first, in due-date order —
   and clear the overdue list before it grows.

## What the sample output looks like

Running the script on the sample file, with the reference date
2026-11-18, gives, for the 14 fictional checks:

- By status: Done 7, In progress 4, Not started 3
- Done: 7 of 14 applicable checks (50%)
- By category: Account hygiene 5, Mail flow 4, Anti-phishing 2,
  Awareness 2, Authentication 1
- Overdue: none
- Due within 14 days: E14 — Remove mailboxes of staff who left
  (2026-11-20, in 2 days, High), E06 — Block executable
  attachments at the gateway (2026-11-25, in 7 days, High),
  E09 — Review mailbox forwarding and delegation rules
  (2026-11-28, in 10 days, Medium), E04 — Publish a DMARC
  policy (p=quarantine) (2026-11-30, in 12 days, High)
- Due within 30 days adds: E10 — Disable legacy mail protocols
  (2026-12-05, in 17 days, High), E07 — Run a phishing
  simulation for all staff (2026-12-10, in 22 days, Medium),
  E13 — Require encrypted mail for finance and HR messages
  (2026-12-15, in 27 days, Medium)
- High priority and not done yet: E14 (due 2026-11-20,
  In progress), E06 (due 2026-11-25, In progress), E04 (due
  2026-11-30, In progress), E10 (due 2026-12-05, Not started)

Those numbers come from the fictional sample rows in the CSV,
not from any real organisation. Recount them yourself with the
script — that is the point of the exercise.

## Sample / Demo notice

All controls, dates, and owners in this repo are fictional
samples for learning. The diagram in `docs/diagram.png` is a
locally generated illustration labelled "Sample / Demo" — it is
not a screenshot of a real system, and this template does not
claim any production use.

## License

MIT — see `LICENSE`.
