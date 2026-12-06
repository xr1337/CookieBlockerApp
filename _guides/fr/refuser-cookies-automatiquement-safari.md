---
title: Refuser automatiquement les bandeaux cookies dans Safari
description: Se débarrasser des bandeaux cookies sur iPhone, iPad et Mac - ce que Safari sait faire, ce que font les extensions, et pourquoi refuser vaut mieux que masquer.
lang: fr
ref: reject-popups
permalink: /fr/guides/refuser-cookies-automatiquement-safari/
date: 2026-11-30
summary: Safari n'a aucun réglage contre les bandeaux cookies. Une extension Safari peut soit les masquer (vous n'avez alors jamais répondu), soit cliquer pour vous sur « Refuser ». Cookie DNT refuse, puis supprime les cookies du site quand vous le quittez.
---

Depuis le RGPD, presque chaque site vous demande d'accepter les cookies. Safari ne peut pas répondre à votre place.

## Masquer ou refuser ?

- **Masquer :** le bandeau disparaît, mais vous n'avez jamais répondu. Certains sites chargent quand même leurs traceurs.
- **Refuser :** l'extension clique sur le bouton du site lui-même, comme **Tout refuser** ou **Continuer sans accepter**. Le site enregistre votre refus.

Refuser protège mieux votre vie privée. Masquer sert de solution de repli quand il n'y a pas de bouton de refus.

## Ce que fait Cookie DNT

Depuis la version 2.12, [Cookie DNT](/) fait les deux, dans cet ordre :

1. Quand un bandeau cookies apparaît, il choisit « Refuser » ou « Uniquement les cookies nécessaires ».
2. S'il n'y a pas d'option de refus, le bandeau est masqué.
3. Quand vous fermez l'onglet, Cookie DNT peut aussi supprimer les cookies du site, y compris ceux déposés avant votre réponse.

Il s'appuie sur les règles open source autoconsent de DuckDuckGo, qui couvrent les outils de consentement courants comme OneTrust, Cookiebot, Didomi et Usercentrics. Tous les bandeaux de tous les sites ne sont pas reconnus. Si un site pose problème, mettez la fonction en pause pour ce site depuis le menu de l'extension.

## Activer une extension dans Safari

- **iPhone et iPad :** **Réglages > Apps > Safari > Extensions**, touchez l'extension, activez-la et autorisez-la sur tous les sites web.
- **Mac :** **Safari > Réglages > Extensions**, cochez l'extension et autorisez-la sur tous les sites web.

## Est-ce que ça casse les sites ?

Rarement. Le refus laisse passer les cookies nécessaires au fonctionnement du site, comme la connexion et le panier.

## Cookie DNT bloque-t-il les publicités ?

Non. Cookie DNT refuse les bandeaux cookies et supprime les cookies. Pour les publicités et les traceurs, utilisez en plus un bloqueur de contenu.
