---
title: Safari-Cookies automatisch löschen, wenn du den Tab schließt
description: Safari hat keine Einstellung „Cookies beim Schließen löschen“. Die drei Möglichkeiten auf iPhone, iPad und Mac – und welche dich angemeldet lässt.
lang: de
ref: auto-delete
permalink: /de/guides/safari-cookies-automatisch-loeschen/
date: 2026-11-30
summary: Safari kann Cookies nicht automatisch löschen, wenn du einen Tab schließt. Du hast drei Optionen – Privates Surfen (löscht alles und meldet dich überall ab), Websitedaten von Hand löschen oder eine Safari-Erweiterung wie Cookie DNT, die Cookies nur für die Websites löscht, die du auswählst.
---

Firefox kann Cookies beim Beenden löschen, für Chrome gibt es die Erweiterung Cookie AutoDelete. Safari hat beides nicht. In Apples Support-Forum fragen Nutzer seit Jahren danach.

## Option 1: Privates Surfen

Ein privater Tab behält seine Cookies nur, solange er offen ist.

- **iPhone und iPad:** Safari öffnen, auf die Tab-Übersicht tippen, zu **Privat** wischen und einen Tab öffnen.
- **Mac:** **Ablage > Neues privates Fenster** (Umschalt-Befehl-N).

**Der Haken:** Jede Website vergisst dich – auch dein E-Mail-Konto, deine Bank und alles, wo du angemeldet bleiben willst.

## Option 2: Websitedaten von Hand löschen

- **iPhone und iPad:** **Einstellungen > Apps > Safari > Erweitert > Website-Daten > Alle Website-Daten entfernen** und mit **Jetzt entfernen** bestätigen. (Bis iOS 17: **Einstellungen > Safari**.)
- **Mac:** **Safari > Einstellungen > Datenschutz > Websitedaten verwalten … > Alle entfernen**.

**Der Haken:** Es ist Handarbeit, und es trifft alle Websites gleichzeitig. Mehr dazu in [Cookies auf dem iPhone löschen](/de/guides/cookies-iphone-loeschen/).

## Option 3: Eine Safari-Erweiterung, die pro Website löscht

So funktioniert Cookie AutoDelete in Chrome und Firefox – und so arbeitet [Cookie DNT](/) in Safari:

1. Cookie DNT installieren und die Erweiterung in Safari aktivieren (**Einstellungen > Apps > Safari > Erweiterungen**).
2. Eine Website öffnen, die dich nicht wiedererkennen soll, das Erweiterungsmenü öffnen und das Löschen für diese Website einschalten.
3. Sobald kein Tab mehr auf dieser Website ist, löscht Cookie DNT ihre Cookies, den localStorage, den sessionStorage und IndexedDB.

Websites, die du nicht einschaltest, behalten ihre Cookies – du bleibst dort angemeldet. Du kannst es auch umdrehen: Alles wird gelöscht, außer den Websites auf deiner Ausnahmeliste (Platzhalter wie `*.example.com` funktionieren). Statt auf das Schließen des Tabs zu warten, kannst du auch einen Timer von Sekunden bis Stunden einstellen.

## Was passt zu dir?

| Du willst … | Nimm |
|---|---|
| Nie etwas speichern | Privates Surfen |
| Einmal alles zurücksetzen | Alle Website-Daten entfernen |
| Bei manchen Websites angemeldet bleiben, von den anderen vergessen werden | Eine Erweiterung wie Cookie DNT |

## Macht Safaris Tracking-Schutz das nicht schon?

Nur teilweise. Der Schutz vor websiteübergreifendem Tracking schränkt Drittanbieter-Cookies ein. Die Cookies, mit denen eine Website dich beim nächsten Besuch wiedererkennt, löscht er nicht, wenn du sie verlässt.
