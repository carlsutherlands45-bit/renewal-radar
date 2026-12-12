# 📡 Renewal Radar

A free, private, one-page **subscription & deadline audit**. Enter your
subscriptions, free trials, price rises, and deadlines; see what they cost per
month and per year, what's renewing in the next 30 days, and export calendar
reminders so nothing renews by surprise.

Born from a real December of trials and renewals: a trial that converted, a
price rise scheduled months out, and charges that only showed up after the
fact. The fix isn't another account or a bank connection — it's a 10-minute
audit and a calendar that reminds you in time to decide.

*Working title — "Renewal Radar" needs a trademark check before any
commercial use.*

## How to open and use it

1. Open `index.html` in any modern web browser (double-click the file, or
   serve the folder with any static host). No build step, no dependencies,
   no internet connection required.
2. The page starts with three clearly-labeled **sample entries** so you can
   see how it works. Clear them with **Clear samples** whenever you're ready.
3. **Add** each subscription or deadline: name, cost, billing cycle
   (weekly / monthly / quarterly / yearly / one-time), next renewal or due
   date, and how many days before you want a reminder (1 / 3 / 7 / 14).
4. Read the dashboard: averaged **monthly** and **yearly** totals, how many
   items are **due in the next 30 days** and what they'll cost, and the full
   list sorted by next date with overdue/soon badges.
5. **Delete** any item with its Delete button, or **Delete everything** to
   wipe the page clean.
6. Click **Export calendar reminders (.ics)** and import the downloaded file
   into Google Calendar, Apple Calendar, or Outlook. Each item becomes an
   all-day event on its renewal date with an alarm at your chosen reminder
   time — your calendar app does the reminding, so no server is involved.

## Privacy

- **No account, no sign-up, no bank link, no tracking.**
- All data is stored only in your browser via `localStorage` on this device.
  Nothing is sent anywhere; the page makes no network requests.
- Deleting is real: **Delete everything** (or clearing your browser's site
  data) erases the list permanently. That also means there's no backup —
  export the .ics reminders for anything important, and re-export after big
  changes.

## What it deliberately does not do (v1)

Accounts or cloud sync, email/SMS reminders, bank connections, automatic
subscription detection, auto-cancelling, payments, or keep/kill advice.
It shows you the dates and the totals; the decision stays yours.

## Next validation steps (before spending anything)

From the wealth plan (`~/workspace/wealth-plan/plan-2026-12-12.md`,
Workstream 3):

1. **5–10 problem interviews** with people Carl knows: last surprise
   renewal, what it cost, how they track renewals now, and whether manual
   entry + a calendar reminder would actually work for them.
2. **Observed test with ≥10 non-friend users** (only in communities that
   permit feedback posts — no spam): can they add 3 items unaided, find a
   cancel-by date, and export the calendar file? How do they react to
   "$9 once for an offline/printable pack?"
3. **Proceed signal (~2 weeks):** 10 people complete the audit; 5 found
   something forgotten or would reuse it; 3 show paid intent at a stated
   price; 2 unsolicited shares or feature requests.
4. **Kill/pivot signal:** after 2 channels / ~30 qualified people — fewer
   than 5 completions, no paid intent, or the real demand is bank detection
   or email reminders. Then it stays a portfolio piece and the next
   prototype gets the effort. No domain, ads, or hosting purchases to rescue
   weak validation.

If validated, honest monetisation tests are a tip jar, a $9–$15 one-off
offline/printable pack, and using it as a freelance lead-in ("I build
private one-page trackers for small businesses"). The reliable return is the
portfolio piece itself; meaningful recurring income is not forecast.

## Tech notes

Single self-contained `index.html`: plain HTML/CSS/vanilla JS, no external
dependencies. Mobile-friendly, keyboard-focusable, print stylesheet included
(print the page for a paper checklist). Dates are parsed as local dates to
avoid timezone off-by-one errors; one-time deadlines appear in the due list
and calendar export but add $0 to recurring monthly/yearly totals.
