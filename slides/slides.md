---
# try also 'default' to start simple
theme: default
colorSchema: light
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
# background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
---

# Poker Game Intro

Max Edinger / Yiwei Liu / Marcel Schneider

---
layout: two-cols
layoutClass: "relative gap-6 !grid-cols-[2fr_1fr]"
---

# Ziel für heute

- Alle implementieren auf Basis eines der Starter-Clients einen eigenen Poker-Bot.
- Die Poker-Bots treten von Beginn an fortlaufend gegeneinander an und sammeln Punkte.
- Inkrementelles Vorgehen ist Trumpf: Bots in kleinen Schritten verbessern und live schalten.
- Das Abschneiden der Bots in den Pokerrunden kann ständig mitverfolgt werden.
- Die erste halbe Stunde nach dem Intro: ohne KI-Nutzung.

::right::

<img src="/img/intro.jpeg" alt="Poker Intro" style="position: absolute; top: 0; right: 0; width: 33.333%; height: 100%; object-fit: cover;">

---
layout: two-cols
layoutClass: "gap-6 !grid-cols-[2fr_1fr]"
---

# Inspiration und Motivation

<p></p>

|          |                                                                                                |
|----------|------------------------------------------------------------------------------------------------|
| **2011** | Poker Coding Contest von *Nicolas Botzet* und *Steven Collins* (SoCraTes-Konferenz)            |
| **2012** | Umsetzung derselben Idee für Mäxchen von *Conrad Thrukal*                                      |
| **2023** | Mäxchen Coding Contest am Weihnachts-Unitworkshop der Fullstack-Ninjas                         |
| **2026** | Neuimplementierung Pokerumgebung nach den beiden Vorbildern zum Wissensaufbau Go und AI-Coding |

::right::

<img src="https://www.socrates-conference.de/_astro/socrates.BvJglnHz.png" alt="SoCraTes Conference" class="mt-10 w-full">

---
layout: center
---

# Aufbau der Poker-Umgebung

<img src="/img/components.svg" alt="Komponenten" class="w-65% mx-auto">

---
clicks: 30
---

# UDP-Nachrichtenaustausch

<UdpAblauf :clicks="$clicks" />

---
layout: center
---

<img src="/img/hands.jpeg" alt="Poker Hands" class="w-80% mx-auto" >

---

# Spielregeln

- Wir spielen **Texas Hold'em** mit 2 Handkarten und 5 gemeinsamen Board-Karten.
- Mögliche Spieleraktionen in einer Setzrunde: `CHECK`, `CALL`, `RAISE`, `FOLD`.
  - Starter-Clients für **Go, Java und TypeScript** machen initial immer einen `CALL`.
  - Ungültige Spieleraktionen führen zu einem Auto-`FOLD` vom Server.
- Maximal ein `RAISE` pro Spieler und Setzrunde, immer um einen Big Blind, kein All-in.
- Pro Runde: zufällige Spielerreihenfolge und ein Startguthaben von 1.000 Chips.
- **Big Blind** und **Small Blind** werden vom Server automatisch eingezogen.
- Kartennotation aus Wert + Farbe, z. B. `As` (Pik-Ass), `Th` (Herz-Zehn).
- Im **Spectator** wird aus Gewinnen und Verlusten der Spieler eine Gesamtwertung berechnet.
- Ausführliche Variante siehe `README.md` und `MESSAGES.md` im Repository.

---

# Demo


---