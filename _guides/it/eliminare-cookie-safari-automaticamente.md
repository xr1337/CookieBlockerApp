---
seo_title: "Eliminare i cookie di Safari alla chiusura del pannello"
title: Eliminare automaticamente i cookie di Safari quando chiudi un pannello
description: Safari non ha un'opzione "elimina i cookie alla chiusura". Le tre soluzioni su iPhone, iPad e Mac, e quale ti lascia connesso.
lang: it
ref: auto-delete
permalink: /it/guides/eliminare-cookie-safari-automaticamente/
date: 2026-11-30
summary: Safari non può eliminare i cookie automaticamente quando chiudi un pannello. Le opzioni sono la navigazione privata (cancella tutto e ti disconnette ovunque), la rimozione manuale dei dati dei siti web, oppure un'estensione di Safari come Cookie DNT che elimina i cookie solo per i siti che scegli tu.
---

Firefox può cancellare i cookie alla chiusura e per Chrome c'è l'estensione Cookie AutoDelete. Safari non ha né l'una né l'altra. Sui forum di supporto Apple la richiesta torna da anni.

## Soluzione 1: navigazione privata

Un pannello privato conserva i cookie solo finché resta aperto.

- **iPhone e iPad:** apri Safari, tocca il pulsante dei pannelli, scorri fino a **Privata** e apri un pannello.
- **Mac:** **File > Nuova finestra privata** (Maiusc-Comando-N).

**Il limite:** ogni sito si dimentica di te, compresi email, banca e tutti i siti in cui vuoi restare connesso.

## Soluzione 2: rimuovere i dati dei siti a mano

- **iPhone e iPad:** **Impostazioni > App > Safari > Avanzate > Dati dei siti web > Rimuovi tutti i dati dei siti web**, poi **Rimuovi adesso**. (Fino a iOS 17: **Impostazioni > Safari**.)
- **Mac:** **Safari > Impostazioni > Privacy > Gestisci dati siti web… > Rimuovi tutto**.

**Il limite:** è manuale e cancella tutti i siti insieme. Dettagli in [cancellare i cookie su iPhone](/it/guides/cancellare-cookie-iphone/).

## Soluzione 3: un'estensione di Safari che elimina sito per sito

È il funzionamento di Cookie AutoDelete su Chrome e Firefox, ed è quello che fa [Cookie DNT](/) in Safari:

1. Installa Cookie DNT e attiva l'estensione in Safari (**Impostazioni > App > Safari > Estensioni**).
2. Apri un sito che non deve ricordarsi di te, apri il menu dell'estensione e attiva l'eliminazione per quel sito.
3. Quando nessun pannello è più aperto su quel sito, Cookie DNT elimina cookie, localStorage, sessionStorage e IndexedDB.

I siti che non attivi conservano i cookie, quindi lì resti connesso. Puoi anche invertire la logica: eliminare tutto tranne i siti nella tua lista di eccezioni (i caratteri jolly come `*.example.com` funzionano). Invece di aspettare la chiusura del pannello, puoi impostare un timer da pochi secondi a ore.

## Quale scegliere?

| Vuoi… | Usa |
|---|---|
| Non salvare mai nulla | La navigazione privata |
| Ripartire da zero una volta | Rimuovi tutti i dati dei siti web |
| Restare connesso ad alcuni siti, essere dimenticato dagli altri | Un'estensione come Cookie DNT |

## La protezione dal tracciamento di Safari non lo fa già?

Solo in parte. Limita i cookie di terze parti, ma non elimina i cookie che un sito usa per riconoscerti alla visita successiva.
