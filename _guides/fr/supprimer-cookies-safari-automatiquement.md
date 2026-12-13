---
seo_title: "Supprimer les cookies Safari à la fermeture d'un onglet"
title: Supprimer automatiquement les cookies Safari à la fermeture d'un onglet
description: Safari n'a pas de réglage « supprimer les cookies à la fermeture ». Les trois solutions sur iPhone, iPad et Mac, et celle qui vous garde connecté.
lang: fr
ref: auto-delete
permalink: /fr/guides/supprimer-cookies-safari-automatiquement/
date: 2026-11-30
summary: Safari ne peut pas supprimer les cookies automatiquement quand vous fermez un onglet. Vos options - la navigation privée (tout est effacé, vous êtes déconnecté partout), l'effacement manuel des données de sites, ou une extension Safari comme Cookie DNT qui supprime les cookies uniquement pour les sites que vous choisissez.
---

Firefox sait effacer les cookies à la fermeture, et Chrome a l'extension Cookie AutoDelete. Safari n'a ni l'un ni l'autre. La question revient depuis des années sur les forums d'assistance d'Apple.

## Solution 1 : la navigation privée

Un onglet privé garde ses cookies seulement tant qu'il est ouvert.

- **iPhone et iPad :** ouvrez Safari, touchez le bouton des onglets, balayez jusqu'à **Privée** et ouvrez un onglet.
- **Mac :** **Fichier > Nouvelle fenêtre privée** (Maj-Commande-N).

**Le problème :** tous les sites vous oublient, y compris votre messagerie, votre banque et tout ce sur quoi vous voulez rester connecté.

## Solution 2 : effacer les données de sites à la main

- **iPhone et iPad :** **Réglages > Apps > Safari > Avancé > Données de sites > Supprimer les données de sites**, puis **Supprimer**. (Jusqu'à iOS 17 : **Réglages > Safari**.)
- **Mac :** **Safari > Réglages > Confidentialité > Gérer les données de sites web… > Tout supprimer**.

**Le problème :** c'est manuel, et tous les sites sont effacés d'un coup. Détails dans [effacer les cookies sur iPhone](/fr/guides/effacer-cookies-iphone/).

## Solution 3 : une extension Safari qui supprime site par site

C'est le principe de Cookie AutoDelete sur Chrome et Firefox, et c'est ce que fait [Cookie DNT](/) dans Safari :

1. Installez Cookie DNT et activez l'extension dans Safari (**Réglages > Apps > Safari > Extensions**).
2. Ouvrez un site qui ne doit pas se souvenir de vous, ouvrez le menu de l'extension et activez la suppression pour ce site.
3. Dès qu'aucun onglet n'est plus ouvert sur ce site, Cookie DNT supprime ses cookies, son localStorage, son sessionStorage et ses bases IndexedDB.

Les sites que vous n'activez pas gardent leurs cookies : vous y restez connecté. Vous pouvez aussi inverser la logique - tout supprimer sauf les sites de votre liste d'exceptions (les jokers comme `*.example.com` fonctionnent). Au lieu d'attendre la fermeture de l'onglet, vous pouvez aussi régler une minuterie, de quelques secondes à plusieurs heures.

## Laquelle choisir ?

| Vous voulez… | Utilisez |
|---|---|
| Ne jamais rien garder | La navigation privée |
| Repartir de zéro une fois | Supprimer les données de sites |
| Rester connecté à certains sites, être oublié des autres | Une extension comme Cookie DNT |

## La protection anti-pistage de Safari ne le fait-elle pas déjà ?

En partie. Elle limite les cookies tiers, mais ne supprime pas les cookies qu'un site utilise pour vous reconnaître à la prochaine visite.
