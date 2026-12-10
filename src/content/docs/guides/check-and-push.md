---
title: Check and upload
description: How Check validates your changes with Meta, how to choose what to push or throw away, and what happens when Meta refuses something or the API limit is reached.
---

Every edit you make waits on your computer as a pending change. The toolbar counts them:
**⬆ Push 3 changes**. The **▾** at the right end of that button holds the rest: **✔ Check changes** and
**Discard changes**.

## Check

**⬆ Push ▾ → ✔ Check changes (validate only)** (<kbd>Ctrl</kbd>+<kbd>K</kbd>) sends every pending change
to Meta with *validate only*: Meta runs all of its checks (budgets, targeting, policies, required fields) and
applies nothing. The answer for each change shows in **Results** at the bottom of the window. Check as often
as you like.

## Push

**⬆ Push N changes** (<kbd>Ctrl</kbd>+<kbd>P</kbd>) opens **Upload changes to Meta**. It lists the changes
as a tree: campaigns by name, their ad sets, and their ads. Each row shows what it changes, field by field,
with the old and new values. For an ad, that means its texts, media, page and Instagram account.

**Choose what goes.** Every row has a box. Untick what should wait, and it stays pending for a later push.

- A campaign's or ad set's box ticks or unticks everything inside it. It is half-filled when only part is
  ticked.
- What a ticked item needs goes with it: a new ad brings its new ad set and campaign.
- Unticking a new campaign or ad set unticks what is created inside it, since that can't be created
  without it.
- What you untick stays unticked while the editor is open.

Then:

- **✔ Check the selected first** validates only the ticked items, without leaving the window;
- **Overwrite even if changed on Meta since download**: see [Conflicts](#conflicts);
- **Pause between writes (ms)**: Meta limits bursts of edits, and the default (300 ms) keeps clear of that;
- **⬆ Push N change(s) now** sends the ticked changes; **Cancel** closes the window and sends nothing.

The editor sends campaigns first, then ad sets, then ads, so new ad sets can go into new campaigns. Temporary
ids (`new_1`…) are replaced by Meta's real ids as items are created. The account is saved on your computer
after every successful write: if the push stops halfway, push again and it continues from where it stopped.

**✖ Cancel** in the toolbar stops a push after the requests already on their way.

From the command line, `mae push --only <ids>` works the same way: those items and what they need.

## Discard changes

To throw changes away instead of pushing them, open **⬆ Push ▾ → Discard changes** and pick **All
changes**, **Campaigns**, **Ad sets** or **Ads**. Each shows how many changes it has. Nothing is discarded
yet: the discard window opens with that group ticked, in the same tree as the upload window. Here a ticked
box means *throw it away*.

- The boxes on top tick or untick a whole group, and you can tick any row by hand.
- Discarding a new campaign or ad set also discards what was created inside it.
- Keeping a new ad keeps its new ad set and campaign.

**↺ Discard N changes** puts each ticked item back as it is on Meta, and removes the new ones that were
never pushed. Changed your mind? <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings them back.

To undo one item's changes, select it and use **↺ Revert** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>).

## When Meta refuses something

A change Meta refuses stays pending with a red **!** in the table and *Last error* in Properties, with
Meta's message. The rest of the push goes on, except what depends on it: the ads of an ad set Meta refused
to create wait for it. Fix the field and push again.

Common refusals, and what to do:

| Meta says | What to do |
|---|---|
| The pixel or event of a published ad set cannot change | Duplicate the ad set, set the event in the copy, pause the old one |
| The attribution window of an existing ad set cannot change | Same: set it on a duplicate |
| An ad set under a campaign budget has its own budget | Remove the ad set's budget, or the campaign's |
| The token has no `ads_management` | Log in again, or use a token with that permission ([Access token](/access-token/)) |

## Conflicts

Before writing, the editor reads again the items it is about to change. If someone changed **the same field**
in Ads Manager since your download, that change is skipped and shown as **CONFLICT**, so you don't overwrite
their work by accident. Download again to see their value (your other edits are kept), or tick **Overwrite
even if changed on Meta since download** to send yours anyway.

## API limits

Meta limits how many calls each ad account and app can make. The toolbar shows the account's usage after its
name (**API 52%**; amber from 75%, red from 90%). The editor slows down from 75%, and when Meta blocks the
account it stops at once, keeps what was done and tells you when calls work again, for example *API limited
until 18:42*. Wait until then: retrying makes Meta's lock longer. See
[How syncing works](/reference/how-sync-works/#api-limits).

## After the push

The pushed changes stop being pending, new items get their real ids, and **Results** lists what was done.
Ads with new content go through Meta's review again, as they would in Ads Manager.
