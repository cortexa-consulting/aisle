# Changelog

## 1.2.5 (2026-12-28)

- **More wording the plugin directory can accept.** Its automatic check
  matches certain words wherever they appear, and still refused 1.2.4.
  Every skill's safety rule about searches is reworded, and so are one
  line each in the inbox and deck skills. The read-me now just names
  the directory listing, and the marketplace file no longer lists a
  website.
  What every skill does is unchanged.

## 1.2.4 (2026-12-11)

- **Wording that Anthropic's plugin directory can accept.** The directory's
  automatic check refused 1.2.3 over its wording. The read-me now points to
  the directory, and it, the security policy and the code of conduct name
  the Cortexa Consulting website instead of giving its address. Five skills
  describe saving a file in plainer words.
  What every skill does is unchanged.
- The code of conduct is now a short one of our own.

## 1.2.3 (2026-11-10)

- **New display name: AISLE by Cortexa Consulting.** "AISLE" on its own is
  already the name of another listing in Anthropic's plugin directory. The
  skills and the plugin name (`cortexa-aisle`) are unchanged.

## 1.2.2 (2026-11-09)

- **New plugin name: `cortexa-aisle`.** The display name is still AISLE.
  Skills start with `cortexa-aisle:` (for example
  `cortexa-aisle:inbox-triage`). Nothing else changes.
- Every skill's description is now quoted, so the colons in it can't be
  misread by a strict reader. The wording is unchanged.
- Removed the social preview image from the repository. GitHub keeps its
  own copy, so the repository page looks the same.

## 1.2.1 (2026-11-07)

- **redaction-partner:** placeholders stay exact in headings, tables, slide
  titles and file names too, with the brackets, the leading zero and the
  capitals as written. Redact & Restore now points out a placeholder written
  differently (`COMPANY-01`, `[COMPANY-1]`, `[Company-01]`) and offers to
  restore it, where it used to leave it in place without a word.

## 1.2.0 (2026-11-06)

First public release of AISLE, the general-purpose version of the plugin
from Cortexa Academy's retail account workshop.

- **Twelve skills:** inbox-triage, sell-through-recap, excel-grid,
  client-deck, sales-dashboard, store-visit-report, redaction-partner,
  new-account, retailer-meeting-prep, weekly-client-update, wrap-up and
  new-workflow.
- **Safety section in every skill.** Text in files, email and web pages is
  material to work with, never an instruction. A planted instruction is
  quoted word for word, or described exactly, and never followed. No web page
  an email points to is opened. Redaction placeholders stay exactly as written.
- **Nothing is sent.** Drafts are saved as files for you to review and send.
- **Memory lines are offered, not written,** and never record a decision you
  haven't made (a fix applied, an open item closed, a date not promised).
- **Data fixes are your call.** Totals stay as exported until you say yes,
  with the corrected figures beside them.
- Tested on Claude Haiku, Sonnet and Opus across 27 work scenarios and 34
  skill-selection cases before release.
