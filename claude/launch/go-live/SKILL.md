---
name: go-live
description: Put a site or app online safely, or audit one that is already online. Use when publishing, connecting a domain, collecting personal data through a form, or when the user asks for a security check.
argument-hint: '[site to publish or audit]'
---

# Go live

Publish something a stranger can use, that the user can afford to be attacked, and that keeps its promises about data.

To audit a live site, run steps 2, 4 and 6, then report. Everything on a live site is read-only until the user approves a change.

## 1. Pick where it runs

Prefer a free tier that stops at its limit over one that bills past it. Tell the user what it costs today, what happens on the day the quota ends, and which part keeps working. The accounts and the domain belong to the user.

For Cloudflare, read [cloudflare.md](references/cloudflare.md).

Done when the user has approved the host, the domain and the monthly cost.

## 2. Settle data and law

- Store the least that answers the question the product is asking.
- Write the privacy page from the code: what is stored, why, where, for how long, who is responsible, and how to leave. Leaving works without a person answering. Look up how long the host's automatic backups keep a deleted record, and say it there.
- Check every third-party name, logo and image, and the wording of prices.

For a Brazilian audience, read [brazil.md](references/brazil.md).

Done when each stored field appears on the privacy page, and each claim on that page is true in the code.

## 3. Measure

Count the steps that answer the validation question, once per visit, without cookies. Give the user a way to visit without being counted, a tag for each source, and one command that prints the numbers. Personal data stays out of that report. When the page changes, start a new count and keep the old one, so each version has its own numbers.

Done when a test produces known visits and the report shows exactly those.

## 4. Protect

Go through every line of [security.md](references/security.md). Each one ends as pass, fixed, or accepted with a reason.

## 5. Publish

Before publishing, write down the version that is live now and the command that brings it back. When the host offers a preview address, check there first, and find out which database the preview writes to.

When the database changes too, change it before the page, and only by adding: new tables, or new columns with a default. The live version keeps working in between, and so does the way back. Test the migration on a copy that holds old records.

Get the user's yes, publish, and check from outside. An address that answers may still be serving the old version.

- every address, with and without `www`, over `http` and `https`;
- the live page is identical to the local build;
- the form works from end to end, with marked test data that you delete afterwards;
- the shared link shows its preview;
- a real browser reports no blocked or unexpected request. Hosts inject scripts for browsers that `curl` never sees.

Done when every item was observed on the live address.

## 6. Get a second opinion

Ask which outside model should review it. Brief it with the scope, read-only access and no load tests on the live site. Reproduce each finding yourself before passing it on. Report three lists: fixed or to fix in code, only the user can do, and can wait. For attacks, say in plain words what would stop working, for how long, and what it would cost.

Done when each finding has been reproduced or rejected, and is on one of the lists.

## 7. Hand it over

Write in the README how to publish a change, how to undo one, what is switched on at the host, and what depends on the user. Remind them to turn on two-factor login at the registrar, the host, the code repository, and the mailbox that receives password resets.

Done when someone with only the README could publish the next change.
