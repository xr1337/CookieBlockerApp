---
title: Cookie AutoDelete for Safari? The closest alternative
description: Cookie AutoDelete isn't available for Safari. Here's how to get the same per-site, delete-on-close behaviour on iPhone, iPad and Mac.
date: 2026-11-30
summary: Cookie AutoDelete only exists for Chrome and Firefox. In Safari, Cookie DNT does the same job - it deletes a site's cookies and storage after you close its tab, and keeps the sites on your allow list.
---

[Cookie AutoDelete](https://github.com/Cookie-AutoDelete/Cookie-AutoDelete) is a popular open-source extension for Chrome and Firefox. When you close a tab, it deletes that site's cookies unless the site is on your whitelist. It has never been released for Safari.

## Cookie DNT: the same idea, built for Safari

| | Cookie AutoDelete (Chrome, Firefox) | Cookie DNT (Safari) |
|---|---|---|
| Deletes cookies when the tab closes | Yes | Yes |
| Allow list / whitelist with wildcards | Yes | Yes (`*.example.com`) |
| Delete only chosen sites (greylist style) | Yes | Yes (Selective mode) |
| Clears localStorage and IndexedDB | Yes | Yes |
| Timer-based cleanup | Yes | Yes, seconds to hours |
| Rejects cookie popups | No | Yes |
| iPhone and iPad | No | Yes |
| Syncs settings between devices | No | Yes, via iCloud |

## Two ways to set it up

**Clean everything except my favourites** (like Cookie AutoDelete's default): turn on **Block All Mode** in Cookie DNT and add the sites you want to stay logged into to the allow list.

**Keep everything except a few sites**: leave Block All Mode off and switch cleaning on for individual sites from the extension menu in Safari.

## What about Safari's own settings?

Safari can clear all website data or block all cookies, but it can't clean per site on close. See [how to auto-delete cookies in Safari](/guides/auto-delete-cookies-safari/) for every built-in option and its trade-offs.

## Other alternatives people mention

- **Private Browsing** - deletes everything when you close the tab, including logins.
- **Firefox or Chrome on Mac** - if you're willing to switch browsers, Cookie AutoDelete itself works there. On iPhone and iPad, Chrome and Firefox can't run extensions.
