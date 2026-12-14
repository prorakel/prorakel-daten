# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 14.12.2026:** 6.977 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-13. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
53,8 % der 6.977 Spiele (3.756), die Stärkste Ansage in
75,6 % (5.276), das exakte Ergebnis in 10,9 % (758).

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
| Conference League | 296 | 59,8 % |
| Championship | 252 | 46,0 % |
| League One | 216 | 45,4 % |
| La Liga 2 | 196 | 52,0 % |
| 1. Lig | 177 | 48,0 % |
| Europa League | 176 | 55,7 % |
| 3. Liga | 170 | 52,4 % |
| Champions League | 170 | 60,6 % |
| Serie B | 170 | 43,5 % |
| La Liga | 161 | 55,9 % |
| I Liga | 161 | 40,4 % |
| Ekstraklasa | 159 | 47,8 % |
| Nations League | 156 | 64,1 % |
| Premier League | 149 | 47,7 % |
| Serie A | 148 | 60,1 % |
| Allsvenskan | 145 | 49,7 % |
| Eredivisie | 142 | 50,7 % |
| 2. Bundesliga | 135 | 51,9 % |
| Ligue 2 | 134 | 46,3 % |
| Süper Lig | 134 | 56,0 % |
| Saudi Pro League | 133 | 57,1 % |
| Superettan | 132 | 48,5 % |
| Jupiler Pro League | 126 | 59,5 % |
| Ligue 1 | 126 | 51,6 % |
| Liga Portugal | 123 | 54,5 % |
| 2. Liga | 121 | 55,4 % |
| 1. Division | 120 | 58,3 % |
| Super League 2 | 119 | 54,6 % |
| Eliteserien | 118 | 54,2 % |
| Bundesliga | 117 | 53,0 % |
| First NL | 117 | 35,0 % |
| WM 2026 | 104 | 62,5 % |
| DBU Pokalen | 103 | 53,4 % |
| Super League | 102 | 50,0 % |
| Superliga | 102 | 52,9 % |
| 1. Division | 101 | 43,6 % |
| Premiership | 100 | 52,0 % |
| Bundesliga | 96 | 60,4 % |
| Super League | 95 | 62,1 % |
| League One | 84 | 61,9 % |
| Championship | 83 | 57,8 % |
| HNL | 82 | 51,2 % |
| League Two | 78 | 50,0 % |
| Challenge League | 76 | 57,9 % |
| Veikkausliiga | 72 | 48,6 % |
| Copa del Rey | 71 | 67,6 % |
| Puchar Polski | 61 | 47,5 % |
| First Division | 60 | 46,7 % |
| Türkiye Kupası | 59 | 67,8 % |
| DFB-Pokal | 56 | 67,9 % |
| Schweizer Cup | 56 | 64,3 % |
| FA Cup | 55 | 56,4 % |
| Ykkösliiga | 52 | 59,6 % |
| Premier Division | 52 | 53,8 % |
| Coupe de France | 44 | 61,4 % |
| Griechischer Pokal | 44 | 68,2 % |
| ÖFB Cup | 43 | 72,1 % |
| Hrvatski kup | 39 | 64,1 % |
| Taça de Portugal | 38 | 55,3 % |
| Scottish Cup | 34 | 67,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Coppa Italia | 31 | 67,7 % |
| Belgischer Pokal | 30 | 73,3 % |
| KNVB Beker | 25 | 56,0 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **6.977** | **53,8 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 14.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 53,8 % von 6.977 Spielen aus 67 Wettbewerben (Stand 14.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.977 matches from 67 competitions,
2026-06-11 to 2026-12-13, updated daily. Column names are German: `datum` date ·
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
