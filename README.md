# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 04.12.2026:** 6.357 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-03. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,3 % der 6.357 Spiele (3.455), die Stärkste Ansage in
75,5 % (4.801), das exakte Ergebnis in 11,2 % (709).

## Datei

`prognosen.csv` — eine Zeile je Spiel, UTF-8, Komma-getrennt.

| Spalte | Bedeutung |
|---|---|
| `datum` | Spieltag (deutsche Zeit) |
| `wettbewerb` | Kürzel des Wettbewerbs (Tabelle unten) |
| `heim`, `gast` | Mannschaften |
| `tendenz` | `1` Heimsieg · `X` Unentschieden · `2` Auswärtssieg |
| `ergebnis_prognose` | wahrscheinlichstes Ergebnis laut Engine |
| `staerkste_ansage` | die Aussage mit der höchsten Wahrscheinlichkeit für dieses Spiel |
| `staerkste_ansage_wahrscheinlichkeit` | vor dem Anpfiff angesagte Wahrscheinlichkeit (0–1) |
| `endstand_90_min` | Endstand nach 90 Minuten (ohne Verlängerung/Elfmeterschießen) |
| `tendenz_getroffen`, `ergebnis_getroffen`, `staerkste_ansage_getroffen` | `1` getroffen · `0` verfehlt |
| `rps` | Ranked Probability Score der 1X2-Prognose (kleiner = besser) |

Gezählt wird je Spiel die **letzte Prognose vor dem Anpfiff**; nachträglich
ändert sich keine Zeile. Methode in einem Satz: Elo für die Stärke, Poisson für
die Tore — ausführlich unter [So rechnet das Orakel](https://prorakel.de/so-funktionierts?via=github).

## Je Wettbewerb

| Wettbewerb | Spiele | Tendenz getroffen |
|---|---|---|
| Conference League | 278 | 59,7 % |
| Championship | 216 | 47,7 % |
| League One | 203 | 45,3 % |
| La Liga 2 | 172 | 51,2 % |
| 1. Lig | 160 | 46,2 % |
| Europa League | 158 | 55,7 % |
| Nations League | 156 | 64,1 % |
| Champions League | 152 | 64,5 % |
| 3. Liga | 150 | 49,3 % |
| I Liga | 144 | 42,4 % |
| Allsvenskan | 144 | 49,3 % |
| Ekstraklasa | 142 | 47,2 % |
| La Liga | 141 | 57,4 % |
| Serie B | 140 | 44,3 % |
| Superettan | 132 | 48,5 % |
| Premier League | 130 | 49,2 % |
| Serie A | 130 | 63,1 % |
| Eredivisie | 126 | 50,8 % |
| 1. Division | 119 | 58,8 % |
| Jupiler Pro League | 117 | 61,5 % |
| 2. Bundesliga | 117 | 51,3 % |
| Ligue 2 | 117 | 47,0 % |
| Saudi Pro League | 117 | 58,1 % |
| Süper Lig | 117 | 55,6 % |
| First NL | 111 | 36,0 % |
| Ligue 1 | 108 | 53,7 % |
| Liga Portugal | 106 | 53,8 % |
| 2. Liga | 105 | 58,1 % |
| Super League 2 | 104 | 51,9 % |
| WM 2026 | 104 | 62,5 % |
| Eliteserien | 102 | 52,0 % |
| DBU Pokalen | 100 | 52,0 % |
| Bundesliga | 99 | 54,5 % |
| Superliga | 96 | 54,2 % |
| 1. Division | 95 | 43,2 % |
| Super League | 90 | 50,0 % |
| Premiership | 90 | 52,2 % |
| Bundesliga | 84 | 59,5 % |
| Super League | 83 | 65,1 % |
| HNL | 75 | 53,3 % |
| League One | 74 | 63,5 % |
| Championship | 73 | 58,9 % |
| Veikkausliiga | 72 | 48,6 % |
| Copa del Rey | 71 | 67,6 % |
| League Two | 69 | 49,3 % |
| Challenge League | 66 | 59,1 % |
| First Division | 60 | 46,7 % |
| Puchar Polski | 59 | 49,2 % |
| Türkiye Kupası | 59 | 67,8 % |
| DFB-Pokal | 56 | 67,9 % |
| Schweizer Cup | 56 | 64,3 % |
| Ykkösliiga | 52 | 59,6 % |
| Premier Division | 52 | 53,8 % |
| Coupe de France | 44 | 61,4 % |
| Griechischer Pokal | 44 | 68,2 % |
| ÖFB Cup | 43 | 72,1 % |
| Hrvatski kup | 39 | 64,1 % |
| FA Cup | 38 | 57,9 % |
| Taça de Portugal | 38 | 55,3 % |
| Scottish Cup | 34 | 67,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Coppa Italia | 31 | 67,7 % |
| KNVB Beker | 25 | 56,0 % |
| Belgischer Pokal | 22 | 81,8 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **6.357** | **54,3 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 04.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,3 % von 6.357 Spielen aus 67 Wettbewerben (Stand 04.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.357 matches from 67 competitions,
2026-06-11 to 2026-12-03, updated daily. Column names are German: `datum` date ·
`wettbewerb` competition · `heim`/`gast` home/away · `tendenz` 1/X/2 call ·
`ergebnis_prognose` most likely score · `staerkste_ansage` the statement with
the highest probability, `staerkste_ansage_wahrscheinlichkeit` its pre-match
probability · `endstand_90_min` score after 90 minutes · `…_getroffen` hit (1)
or miss (0) · `rps` ranked probability score. Licence CC BY 4.0, attribution
“Prorakel, prorakel.de”. Prorakel is an analysis service, not a gambling service.

## Lizenz

Daten: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)
(Volltext in `LICENSE`) — freie Nutzung mit Quellenangabe „Prorakel, prorakel.de".

Prorakel ist ein Analyse-Angebot, kein Glücksspielangebot. Die Prognosen sind
Wahrscheinlichkeiten, keine Gewissheiten.

Auch ein Orakel kennt seine Grenzen.
