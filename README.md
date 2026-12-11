# Poker Game

Dieses Projekt bietet eine Umgebung für kompetitive Poker-Partien, bei denen
mehrere Entwickler jeweils einen eigenen Poker-Bot schreiben, der gegen die
Bots der anderen Teilnehmer antritt. Ein zentraler Server übernimmt die
Spiellogik und kommuniziert mit den Bots über UDP.

## Einstieg

1. **Eigenen Bot wählen/bauen** – es stehen Starter-Clients in drei Sprachen
   zur Verfügung, die jeweils eine einfache "immer CALL"-Strategie
   implementieren und als Ausgangspunkt dienen:
   - [Go-Client](go-client/README.md)
   - [Java-Client](java-client/README.md)
   - [TypeScript-Client](ts-client/README.md)
2. Mit dem Bot am (bereits laufenden) Server anmelden – die
     Server-Adresse wird beim Start des Clients angegeben.
3. **Eigene Strategie implementieren**, indem die Entscheidungslogik des
   jeweiligen Clients angepasst wird (siehe verlinkte Client-READMEs für
   Details zu Struktur, Bauen und Starten).

## Protokoll

Die Kommunikation zwischen Server und Bots erfolgt über ein einfaches,
textbasiertes UDP-Protokoll (`;`-getrennte Felder). Details und alle
Nachrichtentypen sind in [`MESSAGES.md`](MESSAGES.md) beschrieben.

## Spielregeln 

- Gespielt wird **Texas Hold'em** mit den Phasen Pre-Flop, Flop, Turn, River und Showdown.
  - 2 Handkarten pro Spieler, 5 gemeinsame Board-Karten
  - Grundlegendes zu Texas Hold'em bei [Wikipedia](https://de.wikipedia.org/wiki/Texas_Hold%E2%80%99em)
  - Übersicht der [Pokerhände](slides/img/hands.jpeg) und ihrer Wertigkeit
- Für jede Runde werden die Spieler in eine zufällige Reihenfolge gebracht.
  - Position 1: **Dealer**
  - Position 2: **Small Blind** (10 Chips)
  - Position 3: **Big Blind** (20 Chips)
- Die Einsätze für **Small Blind** und **Big Blind** werden vom Server automatisch eingezogen.
- Jeder Spieler startet in jeder Runde mit 1000 Chips.
- Am Ende einer Runde werden die gewonnenen und verlorenen Chips pro Spieler zusammengezählt und als Score zurückgegeben. Verluste sind negativ und Gewinne führen zu positiven Scores.
- In der Gesamtwertung im Spectator werden diese Scores über alle Runden aufsummiert.

## Spieleraktionen & Limitierungen

- Mögliche Spieleraktionen sind `CHECK`, `CALL`, `RAISE` oder `FOLD` (siehe auch [`MESSAGES.md`](MESSAGES.md)).
- Pro Spieler ist **nur 1 Raise pro Betting-Runde (Street)** erlaubt. Ein
    Raise erhöht den aktuellen Einsatz immer um genau **einen Big Blind**
    (keine freie Raise-Höhe).
- Da ein Raise nur um den Big Blind erhöht werden kann, ist ein All-In nicht möglich.
- Ungültige oder zum falschen Zeitpunkt gesendete Aktionen (z. B. `CHECK`
  trotz offenem Einsatz, oder ein zweiter `RAISE` in derselben Street)
  führen ebenfalls zum automatischen Fold.
- Der Einfachheit halber ist bei keinem offenen Einsatz ein `CALL` statt einem `CHECK` erlaubt.

## Kartennotation

- Karten werden als Strings aus **Wert (Rank) und Farbe (Suit)** dargestellt ("Kompakte Poker-Kartennotation").
- Werte:
    - `2` bis `9`
    - `T` (Zehn / Ten)
    - `J` (Bube / Jack)
    - `Q` (Dame / Queen)
    - `K` (König / King)
    - `A` (Ass / Ace)
- Farben:
    - `h` (Herz / Hearts)
    - `d` (Karo / Diamonds)
    - `c` (Kreuz / Clubs)
    - `s` (Pik / Spades)
- Beispiele: `As` steht für Pik-Ass und `Th` für Herz-Zehn
