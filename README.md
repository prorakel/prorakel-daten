# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 05.12.2026:** 6.398 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-04. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,4 % der 6.398 Spiele (3.478), die Stärkste Ansage in
75,4 % (4.827), das exakte Ergebnis in 11,1 % (713).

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
| Championship | 217 | 47,5 % |
| League One | 203 | 45,3 % |
| La Liga 2 | 172 | 51,2 % |
| 1. Lig | 160 | 46,2 % |
| Europa League | 158 | 55,7 % |
| Nations League | 156 | 64,1 % |
| Champions League | 152 | 64,5 % |
| 3. Liga | 151 | 49,7 % |
| I Liga | 146 | 42,5 % |
| Ekstraklasa | 144 | 46,5 % |
| Allsvenskan | 144 | 49,3 % |
| La Liga | 143 | 57,3 % |
| Serie B | 141 | 44,7 % |
| Superettan | 132 | 48,5 % |
| Serie A | 131 | 62,6 % |
| Premier League | 130 | 49,2 % |
| Eredivisie | 127 | 50,4 % |
| Ligue 2 | 123 | 48,0 % |
| Saudi Pro League | 121 | 57,9 % |
| 2. Bundesliga | 119 | 51,3 % |
| 1. Division | 119 | 58,8 % |
| Süper Lig | 118 | 55,9 % |
| Jupiler Pro League | 117 | 61,5 % |
| First NL | 112 | 35,7 % |
| Ligue 1 | 109 | 54,1 % |
| 2. Liga | 107 | 57,9 % |
| Liga Portugal | 107 | 54,2 % |
| Super League 2 | 104 | 51,9 % |
| WM 2026 | 104 | 62,5 % |
| Eliteserien | 103 | 52,4 % |
| Bundesliga | 100 | 55,0 % |
| DBU Pokalen | 100 | 52,0 % |
| 1. Division | 97 | 43,3 % |
| Superliga | 96 | 54,2 % |
| Super League | 90 | 50,0 % |
| Premiership | 90 | 52,2 % |
| Bundesliga | 85 | 60,0 % |
| Super League | 83 | 65,1 % |
| HNL | 75 | 53,3 % |
| Championship | 74 | 59,5 % |
| League One | 74 | 63,5 % |
| Veikkausliiga | 72 | 48,6 % |
| Copa del Rey | 71 | 67,6 % |
| League Two | 70 | 50,0 % |
| Challenge League | 67 | 58,2 % |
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
| FA Cup | 40 | 57,5 % |
| Hrvatski kup | 39 | 64,1 % |
| Taça de Portugal | 38 | 55,3 % |
| Scottish Cup | 34 | 67,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Coppa Italia | 31 | 67,7 % |
| KNVB Beker | 25 | 56,0 % |
| Belgischer Pokal | 24 | 79,2 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **6.398** | **54,4 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 05.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,4 % von 6.398 Spielen aus 67 Wettbewerben (Stand 05.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.398 matches from 67 competitions,
2026-06-11 to 2026-12-04, updated daily. Column names are German: `datum` date ·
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
