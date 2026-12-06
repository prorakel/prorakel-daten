# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 06.12.2026:** 6.530 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-05. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,2 % der 6.530 Spiele (3.536), die Stärkste Ansage in
75,5 % (4.928), das exakte Ergebnis in 11,1 % (723).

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
| Championship | 227 | 48,0 % |
| League One | 204 | 45,1 % |
| La Liga 2 | 176 | 51,7 % |
| 1. Lig | 162 | 45,7 % |
| Europa League | 158 | 55,7 % |
| 3. Liga | 157 | 50,3 % |
| Nations League | 156 | 64,1 % |
| Champions League | 152 | 64,5 % |
| I Liga | 149 | 41,6 % |
| La Liga | 147 | 57,8 % |
| Ekstraklasa | 147 | 46,3 % |
| Serie B | 146 | 44,5 % |
| Allsvenskan | 144 | 49,3 % |
| Premier League | 137 | 48,2 % |
| Serie A | 134 | 61,2 % |
| Superettan | 132 | 48,5 % |
| Eredivisie | 131 | 50,4 % |
| Ligue 2 | 125 | 47,2 % |
| 2. Bundesliga | 123 | 51,2 % |
| Saudi Pro League | 123 | 57,7 % |
| Süper Lig | 121 | 55,4 % |
| 1. Division | 119 | 58,8 % |
| Jupiler Pro League | 117 | 61,5 % |
| First NL | 116 | 35,3 % |
| Ligue 1 | 114 | 52,6 % |
| 2. Liga | 111 | 58,6 % |
| Liga Portugal | 110 | 54,5 % |
| Bundesliga | 106 | 54,7 % |
| Super League 2 | 106 | 52,8 % |
| Eliteserien | 105 | 52,4 % |
| WM 2026 | 104 | 62,5 % |
| DBU Pokalen | 100 | 52,0 % |
| 1. Division | 99 | 43,4 % |
| Superliga | 97 | 53,6 % |
| Premiership | 95 | 51,6 % |
| Super League | 93 | 49,5 % |
| Bundesliga | 87 | 58,6 % |
| Super League | 83 | 65,1 % |
| League One | 79 | 62,0 % |
| Championship | 78 | 57,7 % |
| HNL | 75 | 53,3 % |
| League Two | 74 | 50,0 % |
| Veikkausliiga | 72 | 48,6 % |
| Copa del Rey | 71 | 67,6 % |
| Challenge League | 69 | 58,0 % |
| First Division | 60 | 46,7 % |
| Puchar Polski | 59 | 49,2 % |
| Türkiye Kupası | 59 | 67,8 % |
| DFB-Pokal | 56 | 67,9 % |
| Schweizer Cup | 56 | 64,3 % |
| Ykkösliiga | 52 | 59,6 % |
| Premier Division | 52 | 53,8 % |
| FA Cup | 51 | 54,9 % |
| Coupe de France | 44 | 61,4 % |
| Griechischer Pokal | 44 | 68,2 % |
| ÖFB Cup | 43 | 72,1 % |
| Hrvatski kup | 39 | 64,1 % |
| Taça de Portugal | 38 | 55,3 % |
| Scottish Cup | 34 | 67,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Coppa Italia | 31 | 67,7 % |
| Belgischer Pokal | 28 | 78,6 % |
| KNVB Beker | 25 | 56,0 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **6.530** | **54,2 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 06.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,2 % von 6.530 Spielen aus 67 Wettbewerben (Stand 06.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.530 matches from 67 competitions,
2026-06-11 to 2026-12-05, updated daily. Column names are German: `datum` date ·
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
