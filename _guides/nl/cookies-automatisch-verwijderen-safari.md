---
seo_title: "Cookies automatisch verwijderen in Safari"
title: Cookies automatisch verwijderen in Safari als je een tabblad sluit
description: Safari heeft geen instelling "cookies verwijderen bij sluiten". De drie opties op iPhone, iPad en Mac, en welke je ingelogd houdt.
lang: nl
ref: auto-delete
permalink: /nl/guides/cookies-automatisch-verwijderen-safari/
date: 2026-11-30
summary: Safari kan cookies niet automatisch verwijderen als je een tabblad sluit. Je opties zijn de privémodus (alles weg, overal uitgelogd), websitedata met de hand wissen, of een Safari-extensie zoals Cookie DNT die cookies alleen verwijdert voor de sites die jij kiest.
---

Firefox kan cookies wissen bij afsluiten en voor Chrome bestaat de extensie Cookie AutoDelete. Safari heeft geen van beide. Op de supportfora van Apple wordt er al jaren om gevraagd.

## Optie 1: privémodus

Een privétabblad bewaart cookies alleen zolang het open is.

- **iPhone en iPad:** open Safari, tik op de tabbladenknop, veeg naar **Privé** en open een tabblad.
- **Mac:** **Archief > Nieuw privévenster** (Shift-Command-N).

**Het nadeel:** elke site vergeet je, ook je e-mail, je bank en alles waar je ingelogd wilt blijven.

## Optie 2: websitedata met de hand wissen

- **iPhone en iPad:** **Instellingen > Apps > Safari > Geavanceerd > Websitedata > Verwijder alle websitedata**, dan **Verwijder nu**. (Tot en met iOS 17: **Instellingen > Safari**.)
- **Mac:** **Safari > Instellingen > Privacy > Beheer websitegegevens… > Verwijder alles**.

**Het nadeel:** het is handwerk, en alle sites gaan tegelijk. Meer in [cookies verwijderen op iPhone](/nl/guides/cookies-verwijderen-iphone/).

## Optie 3: een Safari-extensie die per site verwijdert

Zo werkt Cookie AutoDelete in Chrome en Firefox, en zo werkt [Cookie DNT](/) in Safari:

1. Installeer Cookie DNT en zet de extensie aan in Safari (**Instellingen > Apps > Safari > Extensies**).
2. Open een site die je niet mag onthouden, open het extensiemenu en zet verwijderen aan voor die site.
3. Zodra geen enkel tabblad nog op die site staat, verwijdert Cookie DNT de cookies, localStorage, sessionStorage en IndexedDB.

Sites die je niet aanzet houden hun cookies, dus daar blijf je ingelogd. Je kunt het ook omdraaien: alles verwijderen behalve de sites op je uitzonderingslijst (jokertekens zoals `*.example.com` werken). In plaats van te wachten tot het tabblad dicht is, kun je ook een timer instellen van seconden tot uren.

## Wat past bij jou?

| Je wilt… | Gebruik |
|---|---|
| Nooit iets bewaren | Privémodus |
| Eén keer schoon beginnen | Verwijder alle websitedata |
| Bij sommige sites ingelogd blijven, door de rest vergeten worden | Een extensie zoals Cookie DNT |

## Doet de trackingbescherming van Safari dit niet al?

Gedeeltelijk. Die beperkt cookies van derden, maar verwijdert niet de cookies waarmee een site je bij je volgende bezoek herkent.
