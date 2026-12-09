# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 09.12.2026:** 6.664 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-08. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,1 % der 6.664 Spiele (3.603), die Stärkste Ansage in
75,6 % (5.036), das exakte Ergebnis in 11,0 % (734).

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
| Championship | 236 | 47,5 % |
| League One | 204 | 45,1 % |
| La Liga 2 | 183 | 52,5 % |
| 1. Lig | 168 | 47,0 % |
| Champions League | 161 | 63,4 % |
| 3. Liga | 160 | 50,6 % |
| Europa League | 158 | 55,7 % |
| Nations League | 156 | 64,1 % |
| Serie B | 155 | 43,2 % |
| I Liga | 153 | 40,5 % |
| La Liga | 151 | 57,0 % |
| Ekstraklasa | 151 | 47,0 % |
| Allsvenskan | 145 | 49,7 % |
| Premier League | 140 | 47,1 % |
| Serie A | 140 | 61,4 % |
| Eredivisie | 134 | 50,7 % |
| Superettan | 132 | 48,5 % |
| 2. Bundesliga | 126 | 51,6 % |
| Ligue 2 | 126 | 47,6 % |
| Süper Lig | 126 | 55,6 % |
| Saudi Pro League | 124 | 57,3 % |
| 1. Division | 120 | 58,3 % |
| Jupiler Pro League | 117 | 61,5 % |
| Ligue 1 | 117 | 53,8 % |
| First NL | 117 | 35,0 % |
| Liga Portugal | 115 | 54,8 % |
| 2. Liga | 113 | 57,5 % |
| Super League 2 | 112 | 53,6 % |
| Eliteserien | 110 | 52,7 % |
| Bundesliga | 108 | 54,6 % |
| WM 2026 | 104 | 62,5 % |
| Superliga | 102 | 52,9 % |
| 1. Division | 101 | 43,6 % |
| DBU Pokalen | 100 | 52,0 % |
| Super League | 96 | 49,0 % |
| Premiership | 96 | 52,1 % |
| Bundesliga | 90 | 60,0 % |
| Super League | 89 | 62,9 % |
| League One | 79 | 62,0 % |
| HNL | 78 | 52,6 % |
| Championship | 78 | 57,7 % |
| League Two | 74 | 50,0 % |
| Veikkausliiga | 72 | 48,6 % |
| Challenge League | 71 | 57,7 % |
| Copa del Rey | 71 | 67,6 % |
| First Division | 60 | 46,7 % |
| Puchar Polski | 59 | 49,2 % |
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
| **Gesamt** | **6.664** | **54,1 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 09.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,1 % von 6.664 Spielen aus 67 Wettbewerben (Stand 09.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.664 matches from 67 competitions,
2026-06-11 to 2026-12-08, updated daily. Column names are German: `datum` date ·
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
