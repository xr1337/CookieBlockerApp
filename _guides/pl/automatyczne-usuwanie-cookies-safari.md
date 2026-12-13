---
seo_title: "Automatyczne usuwanie cookies w Safari"
title: Automatyczne usuwanie plików cookie w Safari po zamknięciu karty
description: Safari nie ma opcji „usuń cookies po zamknięciu”. Trzy sposoby na iPhonie, iPadzie i Macu – i który pozwala zostać zalogowanym.
lang: pl
ref: auto-delete
permalink: /pl/guides/automatyczne-usuwanie-cookies-safari/
date: 2026-11-30
summary: Safari nie potrafi automatycznie usuwać plików cookie po zamknięciu karty. Masz trzy opcje – przeglądanie prywatne (usuwa wszystko i wylogowuje Cię wszędzie), ręczne usuwanie danych witryn albo rozszerzenie Safari, takie jak Cookie DNT, które usuwa cookies tylko z wybranych przez Ciebie witryn.
---

Firefox potrafi czyścić cookies przy zamykaniu, a dla Chrome istnieje rozszerzenie Cookie AutoDelete. Safari nie ma ani jednego, ani drugiego. Użytkownicy proszą o to na forach wsparcia Apple od lat.

## Sposób 1: przeglądanie prywatne

Karta prywatna przechowuje cookies tylko, dopóki jest otwarta.

- **iPhone i iPad:** otwórz Safari, stuknij przycisk kart, przesuń do **Prywatne** i otwórz kartę.
- **Mac:** **Plik > Nowe okno prywatne** (Shift-Command-N).

**Wada:** każda witryna o Tobie zapomina – także poczta, bank i wszystko, gdzie chcesz pozostać zalogowany.

## Sposób 2: ręczne usuwanie danych witryn

- **iPhone i iPad:** **Ustawienia > Aplikacje > Safari > Zaawansowane > Dane witryn > Usuń wszystkie dane witryn**, a potem **Usuń teraz**. (Do iOS 17: **Ustawienia > Safari**.)
- **Mac:** **Safari > Ustawienia > Prywatność > Zarządzaj danymi witryn… > Usuń wszystko**.

**Wada:** trzeba to robić ręcznie i znikają dane wszystkich witryn naraz. Więcej w poradniku [jak usunąć cookies na iPhonie](/pl/guides/jak-usunac-cookies-iphone/).

## Sposób 3: rozszerzenie Safari, które usuwa dane witryna po witrynie

Tak działa Cookie AutoDelete w Chrome i Firefoksie – i tak działa [Cookie DNT](/) w Safari:

1. Zainstaluj Cookie DNT i włącz rozszerzenie w Safari (**Ustawienia > Aplikacje > Safari > Rozszerzenia**).
2. Otwórz witrynę, która ma Cię nie pamiętać, otwórz menu rozszerzenia i włącz usuwanie dla tej witryny.
3. Gdy żadna karta nie jest już otwarta na tej witrynie, Cookie DNT usuwa jej pliki cookie, localStorage, sessionStorage i IndexedDB.

Witryny, których nie włączysz, zachowują cookies – pozostajesz na nich zalogowany. Możesz też odwrócić logikę: usuwać wszystko oprócz witryn z listy wyjątków (symbole wieloznaczne, np. `*.example.com`, działają). Zamiast czekać na zamknięcie karty, możesz ustawić minutnik – od kilku sekund do kilku godzin.

## Co wybrać?

| Chcesz… | Użyj |
|---|---|
| Nigdy niczego nie zapisywać | Przeglądanie prywatne |
| Jednorazowo wszystko wyczyścić | Usuń wszystkie dane witryn |
| Pozostać zalogowanym na niektórych witrynach, a dla reszty być anonimowym | Rozszerzenie takie jak Cookie DNT |

## Czy ochrona przed śledzeniem w Safari tego nie robi?

Tylko częściowo. Ogranicza cookies stron trzecich, ale nie usuwa plików cookie, dzięki którym witryna rozpozna Cię przy następnej wizycie.
