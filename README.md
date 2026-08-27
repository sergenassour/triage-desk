# Triage Desk

Turns raw usability feedback into a ranked, evidence-cited list of design fixes,
each with EN/AR copy rewrites.

Paste in unstructured research notes (support tickets, session notes, survey
free text, app store reviews) and the tool groups them into distinct usability
problems, ranks those problems by severity and frequency, cites the specific
feedback lines that support each one, and proposes a concrete design fix with
rewritten interface copy in both English and Arabic.

It is a single self-contained HTML file. No build step, no dependencies, no
server. The only external requests are Google Fonts and, in live mode, the
Anthropic API.

## Demo mode (no API key)

Demo mode is the default and needs no key or network access to any model.
Choose "Demo run", submit, and the page renders a fixed, pre-written result set
so you can walk through the full output format: the ranked issues, the evidence
citations, and the bilingual copy rewrites. This is the right mode for a quick
look at what the tool produces.

## Live mode (user-supplied key)

Switch to live mode and paste your own Anthropic API key to run real feedback
through the model. The key is held in the page for the duration of the tab and
is not persisted. The model is editable in the form and defaults to a current
Sonnet model.

### A note on the key handling

Live mode calls the Anthropic API directly from the browser, using a key the
user pastes in, with the
`anthropic-dangerous-direct-browser-access` header set.

That is a deliberate tradeoff for a prototype: it keeps the whole thing to one
file that anyone can open, and the only key involved is the one the person
using it chose to paste. It is not a pattern to ship. In a real product the key
belongs on a server that the browser talks to, so that the key is never handed
to the client, requests can be rate limited and attributed to a user, and the
prompt and model choice are not editable by whoever has the page open. Treat
this repo as a demonstration of the output, not of the architecture.

## Running it

Open `index.html` in a browser, or use the hosted copy on GitHub Pages.
`design-companion.html` is the same file under its original name.

## Dataset

`usability-feedback-sample.csv` holds the 26 synthetic feedback items the
prototype loads by default. Columns: `id`, `source`, `platform`, `locale`,
`rating`, `text`. Sources are app store reviews, moderated usability sessions
and support tickets, across iOS and Android, in English and Arabic. It is
self-created dummy data and contains no confidential information.
