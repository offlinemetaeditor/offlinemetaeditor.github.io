---
title: Access token
description: How the editor connects to your Meta ad accounts. Log in with Facebook, or bring a token of your own, and where the editor keeps it.
---

The editor talks to Meta's Marketing API with an access token: a long string that starts with `EAA`. It acts
with your permissions, so it reaches the same ad accounts you reach in Ads Manager. You rarely need to see
the token: **Log in with Facebook** gets one and stores it for you.

## The welcome screen

The first time you open the editor, after you log out, or from **File → Connect account…**, a welcome
screen helps you connect. Its main button is **Log in with Facebook**. Under it are a link to the token page
and a box to paste a token, and the other ways are under *Other ways to connect*. Once connected, it shows
who the token belongs to and a button to open your ad accounts.

## Log in with Facebook (recommended)

1. Click **Log in with Facebook**. Your browser opens Meta's login.
2. Choose the businesses, ad accounts and pages the editor may use, and approve.
3. The editor window comes to the front, connected. The token is stored in your system's password store,
   so you stay connected next time.

There is nothing to copy and paste. The login goes through the editor's own Meta app, **Offline Ads
Editor**, and asks for these permissions:

| Permission | Needed for |
|---|---|
| `ads_read` | Downloading accounts, checking changes, searching places and interests |
| `ads_management` | Uploading changes, and creating audiences and custom conversions |
| `business_management` | Listing the ad accounts of your businesses |
| `pages_show_list`, `pages_read_engagement` | The names and pictures of the pages your ads run as |

The token you get lasts about 60 days. Meta also asks you to approve the app again every 90 days (its *data
access* date). When either ends within 14 days, the toolbar shows **⚠ Login ends in N d**: click it and log
in again. From the command line: `mae token connect`.

:::note[How the token gets back to the editor]
After you approve, Meta sends your browser to a page of the editor's login server. That page hands the answer
to the editor on your own computer (`127.0.0.1`). The editor finishes the login itself, and the login server
only extends the token to about 60 days. It keeps nothing. If it cannot extend the token, you get a 1 to
2 hour token and the editor says so. See [Privacy and security](/reference/privacy/).
:::

### When the browser can't reach the editor

If you log in on another computer, or your browser can't reach `127.0.0.1`, use the
[token page](https://offline-ads-editor.lucas1gorgal.workers.dev) instead. Log in there through the same
Meta app, copy the token it shows (about 60 days), and paste it under the login button on the welcome
screen. Choose **Save** to keep it or **Use for this session**. From the command line:
`Get-Clipboard | mae token set`.

## Other ways to connect

You can also use a token you make yourself, for example a system user token that never expires.

**A system user token.** In Meta Business Suite, open *Business settings → Users → System users*, add a
system user, give it access to your ad accounts (and the pages the ads run as), then click **Generate new
token**. Pick your app, tick `ads_read` and `ads_management`, and choose an expiry. You need a Meta app of
your own for this, which you create once at [developers.facebook.com](https://developers.facebook.com/apps/).
Meta changes these screens often, so the names may differ a little.

**Paste it.** On the welcome screen, or in **⚙ Settings** (<kbd>Ctrl</kbd>+<kbd>,</kbd>) under *Use a
different access token*, paste the token and click **Save** or **Use for this session**. A token used for
the session is gone when the editor closes.

**Connect through your browser.** Under *Other ways to connect*, click **Connect via your browser**. The
editor opens a small page it serves on your own computer (`127.0.0.1`) with a one-click button called
**⚡ Send token to editor**:

1. Drag that button up to your browser's bookmarks bar.
2. Open the [Graph API Explorer](https://developers.facebook.com/tools/explorer/), pick your app, add
   `ads_read` and `ads_management`, and click **Generate Access Token**. To make it last about 60 days,
   extend it in the [Access Token Debugger](https://developers.facebook.com/tools/debug/accesstoken/).
3. On that page, click your new **⚡ Send token to editor** bookmark. The token goes straight into the
   editor, which checks it and offers to save it.

The page only talks to the editor on your own machine, and a one-time code in the bookmark means only your
click can hand a token over. From the command line: `mae token connect --bookmark`.

**Your own Meta app.** In **⚙ Settings → Log in with Facebook** you can put your own app's ID (and, for a
business app, its Facebook Login for Business configuration ID). With your app's secret stored there too,
**Log in with Facebook** goes through your app and the editor does the whole login itself, without the login
server.

## Where the token is kept

**Save** stores the token in your system's password store: **Windows Credential Manager**, under the name
`Meta-Long-Lived-Access-Token`. Nothing needs to be installed for it. When the editor starts, it looks for a
token in this order:

1. The environment variable `META_ACCESS_TOKEN`.
2. The password store.

The variable is checked first, so it wins over a stored token. Environment variables are plain text in your
Windows profile, and any program you run can read them, so the password store is the safer place. Under
*Where the token is read from* in Settings you can use another variable or name.

:::tip[For scripts]
The token is stored in the format of PowerShell SecretManagement's Credential Manager vault
(`SecretManagement.JustinGrote.CredMan`). Scripts that use such a vault read the same token with
`Get-Secret Meta-Long-Lived-Access-Token -AsPlainText`.
:::

From the command line:

```powershell
mae token connect                 # log in with Facebook, then store the token
Get-Clipboard | mae token set     # store the token you copied
mae token status                  # where it comes from, whose it is, permissions, expiry
```

## Testing, logging out and deleting

- **Test token** asks Meta who the token belongs to, through which app, with which permissions, and when it
  and its data access expire. Settings shows a red warning when the token lacks `ads_read` or
  `ads_management`.
- **Log out** makes the editor stop using the token. A stored token stays stored for your other tools, and
  **Log in with the stored token** brings it back.
- **Delete the stored token…** removes it from the password store after a confirmation. Every tool that
  reads it stops working until a new token is stored.

Command line: `mae token logout`, `mae token login`, `mae token delete --yes`.

## When the token stops working

Meta answers with error **190** when a token expired, was revoked or lost access, and the editor says so
in the log. Log in with Facebook again, or give the editor a new token in any of the ways above. Your
downloaded accounts and pending edits are not affected: they stay on your computer.

The editor never shows the token (Settings shows its first three characters and its length), never writes
it to a file, and sends it only to Meta (and to the login server while you log in with Facebook). See [Privacy and security](/reference/privacy/).
