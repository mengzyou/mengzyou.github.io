---
title: "Privacy Policy"
date: 2026-12-10T00:00:00+08:00
description: How personal mail helper handles Google account data.
---

## Overview

This site hosts the privacy policy for **Personal Mail Helper**, a personal Google
OAuth application used to read and manage the site owner's own Google account data
(Gmail, Calendar, Drive, Contacts, Sheets and Docs) through local automation tools.

The application is used by a single user: the owner of this site
([mengz.you@gmail.com](mailto:mengz.you@outlook.com)).

## Data We Access

When you (the owner) authorize the application, Google grants access to the
following scopes. The application requests only what it needs to provide the
features you asked for:

| Scope | Purpose |
|---|---|
| `gmail.readonly` | Read message headers and bodies so you can search, read and summarize your mail |
| `gmail.send` | Send an email on your explicit request |
| `gmail.modify` | Apply labels (mark read, archive, move to trash) on your explicit request |
| `calendar` | List and read your calendar events |
| `drive` | List and read files in your Drive |
| `contacts.readonly` | Read your contacts |
| `spreadsheets` | Read and update Google Sheets |
| `documents` | Read Google Docs |

## How the Data Is Used

- Access tokens are used **only** to call the Google APIs listed above on behalf of
  the owner.
- Retrieved content is processed **in memory** on the owner's local machine to
  produce the summary, report or action the owner requested.
- No Google user data is transmitted to, stored on, or shared with any third-party
  service, analytics provider, or advertising network.

## Storage and Retention

- OAuth credentials are stored locally on the owner's machine in
  `~/.hermes/google_token.json`, with file permissions restricted to the owner.
- The stored credentials are **never** committed to version control, uploaded to a
  public repository, or transmitted anywhere else.
- Message content retrieved by the application is not persisted beyond the
  session in which it was requested. You can revoke access at any time; revoking
  access causes the stored credentials to become unusable.
- Because the application is personal and single-user, no analytics, telemetry, or
  usage-tracking scripts are used.

## Sharing

Google user data accessed by this application is **not** sold, rented, or shared
with third parties. Data is only accessed within the Google APIs by the owner.

## Data Retention and Deletion

- To permanently delete the stored OAuth credentials, delete the token file at
  `~/.hermes/google_token.json` and revoke the application at
  [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- Revoking access at the Google Account page immediately invalidates all tokens
  issued for this application.

## Changes to This Policy

This policy may be updated as the application's scopes or behavior change. The
"Last updated" date below reflects the most recent revision.

## Contact

Questions about this policy or this application can be sent to
[mengz.you@outlook.com](mailto:mengz.you@outlook.com).

---

Last updated: December 10, 2026
