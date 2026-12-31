---
layout: page
title: Puzzle Hunt Tracker — Privacy Policy
permalink: /puzzle-hunt-tracker/privacy/
nav: false
---

_Last updated: December 31, 2026_

This policy covers Puzzle Hunt Tracker (the "App"), a private tool run by Jack Lowry for a puzzle hunt team.
Only people an administrator has added to the App's allowlist can use it.

### What the App collects

**When you sign in with Google**, the App receives your name, email address, and profile picture URL from your Google account.
It requests only the basic `openid`, `email`, and `profile` scopes.
It cannot read your Gmail, your Drive, or any other data in your Google account.

**What you enter in the App**:
- puzzle names, links, answers, statuses, and notes
- comments
- your actions (for example, "marked a puzzle solved"), recorded in an activity log with your display name

When you comment, your name and email address are stored with the comment.

**Your session**: a cookie holds your signed-in session.
The App uses no analytics, advertising, or tracking cookies.

### Where data is stored

The App has no database of its own.
Hunt data lives in Google Sheets and a Google Drive folder owned by a Google account the App's administrator controls (the "bot account").
The allowlist (team members' names, emails, and roles) is also kept in a Google Sheet there.
Team members get edit access to each hunt's Drive folder through normal Google Drive sharing.

The App is hosted on Vercel.
Like any web host, Vercel may keep standard request logs, such as IP addresses and the pages requested, for a limited time.

### How data is used and shared

Your data is used only to run the App for your team: to show who did what, display comments, and share hunt folders with members.
It is not sold, used for advertising, or shared with anyone outside your team.
Google and Vercel process it only as the App's infrastructure providers.

The App's use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Retention and deletion

Hunt spreadsheets stay in the bot account's Drive until an administrator deletes them.
If an administrator removes you from the allowlist, you can no longer sign in, and your access to the hunt folders is removed.
Comments and activity entries you wrote stay in the hunt's spreadsheets unless you ask for them to be removed.

To have your data removed, or for any question about this policy, email {{ site.email }}.
You can also revoke the App's access to your Google account at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

### Changes

If this policy changes, the date at the top of this page will change too.
