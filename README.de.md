> [!WARNING]
> **Spiele LoL mit der App nicht im Vollbild, davon raten wir dringend ab.** Die Overlays werden in diesem Modus nicht angezeigt. Wähle in LoL den Anzeigemodus **Randlos**: Das Spiel füllt trotzdem den ganzen Bildschirm. In TFT funktioniert Vollbild problemlos.

![MLM-Logo](captures/logo.png)

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Deutsch** · [简体中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

# ModeurLolManager

Ein Begleiter für League of Legends und Teamfight Tactics unter Windows. Er vereint deine Statistiken, die Vorbereitung deiner Spiele und mehrere Overlays, die über dem Spiel angezeigt werden.

<!-- version -->
**[Version 0.59.0 für Windows herunterladen](ModeurLolManager-0.59.0-windows.zip?raw=true)**
<!-- /version -->

Die App gibt es auf Deutsch, Englisch, Französisch, Spanisch, vereinfachtem Chinesisch, Koreanisch und Japanisch. Die Sprache wählst du über den Globus oben im Fenster oder unter **Einstellungen > Aussehen**.

[Neuigkeiten jeder Version ansehen (auf Französisch)](NOUVEAUTES.md)

![Startseite der App](captures/de/accueil.png)

## Was die App macht

- **Vor dem Spiel**: Builds, Runen und Tipps, um deine Champion-Auswahl in LoL vorzubereiten, und die aktuellen Kompositionen für TFT.
- **Während des Spiels**: mehrere Overlays für LoL und TFT. Du bestimmst, was sie zeigen, und platzierst sie, wo du willst.
- **Nach dem Spiel**: dein Verlauf, eine Bilanz und dein Fortschritt.

Die App hat außerdem eine Coaching-Tafel, einen Spielrekorder und saisonale Designs.

## Die Seiten der App

Eine Erklärung pro Menüpunkt links im Fenster, danach das Coaching.

| Seite | Wozu sie dient |
|---|---|
| **Start** | Deine Übersicht für LoL oder TFT: deine Ränge, deine aktuelle Form, deine aktuellen Champions und deine letzten Spiele. |
| **Profil** | Dein Verlauf, deine Statistik pro Champion und deine Meisterschaft. Klick auf ein Spiel, um die Details zu sehen. Die Suche oben öffnet das Profil eines anderen Spielers auf deinem Server. |
| **Fortschritt** | Die Bilanz jedes Spiels im Vergleich zu deinem Schnitt und die Entwicklung deines Spiels: LP, Winrates nach Champion und Position. Du kannst dir auch Ziele setzen. |
| **Champions** | Die Karte jedes Champions: deine Statistik mit ihm, seine Runen und sein Build. Wähl zwischen Kluft, ARAM, ARAM: Mayhem und Arena. |
| **Meine Pools** | Die Champions, die du auf einer Position gern spielst, höchstens 6 pro Pool. Während der Auswahl vergleicht die App die des aktiven Pools und empfiehlt dir einen. |
| **Meine Builds** | Deine eigenen Runenseiten und Gegenstände für einen Champion. Du importierst sie mit einem Klick in LoL. |
| **Matchups** | Dein Duell gegen einen Champion: ein Tipp, die Winrate dieses Duells sowie die gegen ihn gespielten Runen und Gegenstände. Du kannst dort Notizen schreiben, die du in der Auswahl und im Spiel wiederfindest. |
| **Counterpick** | Die besten Picks gegen einen Champion, die Phasen, in denen er am stärksten ist, und Tipps für jeden Champion deines Pools. Klick während der Auswahl auf einen Gegner, um seine Karte zu öffnen. |
| **Champ Select** | Öffnet sich während der Champion-Auswahl. Sie zeigt Picks und Bans, deinen Pool, die Winrate deines Duells sowie Build und Runen zum Importieren. |
| **Im Spiel** | Öffnet sich zu Spielbeginn. Sie zeigt deinen empfohlenen Build, deine Notizen und pro Spieler eine Karte mit Rang, Winrates und KDA. |
| **TFT** | Die aktuellen Kompositionen mit Gegenständen und Synergien und eine Karte zu jeder Figur. Du kannst eigene Kompositionen erstellen und deine liebsten zu Favoriten machen. |
| **Videos** | Der Bildschirmrekorder, hier aktivierbar für LoL, TFT oder beide. Er filmt deine Spiele von selbst und behält Clips deiner Kills in LoL oder der letzten 30 Sekunden mit `F6`. Du wählst Qualität, Ton, Ordner und maximalen Speicherplatz. |
| **Overlays** | Die über dem Spiel angezeigten Panels, mit einer eigenen Anzeige pro Modus. Du wählst Inhalt, Position, Größe und Tastenkürzel und speicherst alles als Preset. |
| **Einstellungen** | Aussehen und Sprache der App, Updates und deine Presets mit LoL-Einstellungen: Tasten, Karte, Oberfläche, Ton und Grafik. Erstell so viele du willst und wende sie mit einem Klick an, auch auf einem anderen Konto. |
| **Coaching** | Ein Tab der Seite Overlays. Er öffnet eine Tafel auf dem Bildschirm, um zu zeichnen, zu schreiben oder Champions auf der Karte der Kluft zu platzieren. `F11` öffnet und schließt sie. |

![Aktuelle TFT-Kompositionen](captures/de/tft.png)

![TFT-Overlay](captures/de/overlay-tft.png)

![Bilanz eines LoL-Spiels](captures/de/bilan.png)

Die gezeigten Spieler sind erfunden.

## Installation

1. Lade die ZIP-Datei herunter, klick sie mit der rechten Maustaste an und wähl „Alle extrahieren“. Leg den Ordner dorthin, wo er bleiben soll, zum Beispiel in deine Dokumente.
2. Wähl in LoL den Anzeigemodus **Randlos**. In TFT passt der Vollbildmodus.
3. Öffne den LoL-Client und starte dann `modeur-lol-manager.exe`.

Lass den LoL-Client offen, auch für TFT: Dort liest die App deine Statistiken.

Die App ist nicht signiert, daher kann Windows einen blauen Bildschirm zeigen. Klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.

Danach aktualisiert sich die App von selbst, außer du schaltest es unter **Einstellungen > Updates** aus. Nach jedem Update zeigt sie dir, was sich geändert hat.

## Tastenkürzel

| Taste | Wirkung |
|---|---|
| `F6` | Speichert die letzten 30 Sekunden als Video, wenn der Rekorder an ist |
| `F7` | Blendet das ganze Overlay aus oder ein |
| `F9` | Blendet bestimmte LoL-Panels ein oder aus oder klappt das von TFT ein |
| `F10` | Verschiebt die Panels auf dem Bildschirm |
| `F11` | Öffnet oder schließt die Coaching-Tafel. `Esc` schließt sie auch |

Die Tasten änderst du unter **Overlays > Allgemein > Tastenkürzel**.

## Kalender der saisonalen Designs

| Design | Daten |
|---|---|
| Neujahr | 31. Dezember, 1. Januar |
| Mondneujahr | Je nach Jahr, siehe unten |
| Valentinstag | 10. bis 15. Februar |
| St. Patrick's Day | 17. März |
| Ostern | Je nach Jahr, siehe unten |
| 1. April | 1. April |
| Eid al-Adha | Je nach Jahr, siehe unten |
| 14. Juli (Frankreich) | 13. bis 15. Juli |
| Sommer | 16. Juli bis 31. August |
| Halloween | 15. Oktober bis 2. November, außer 27. Oktober |
| LoL-Geburtstag | 27. Oktober |
| Worlds | 3. bis 15. November |
| Weihnachten | 1. Dezember bis 6. Januar, außer an Neujahr |

Die Designs kehren jedes Jahr ohne Update zurück. Diese drei wechseln ihre Daten:

| Jahr | Mondneujahr | Ostern | Eid al-Adha |
|---|---|---|---|
| 2027 | 5. bis 9. Februar | 20. bis 29. März | 15. bis 19. Mai |
| 2028 | 25. bis 31. Januar | 8. bis 17. April | 4. bis 8. Mai |
| 2029 | 12. Februar, 13. Februar, 16. bis 18. Februar | 24. bis 31. März, 2. April | 23. bis 27. April |
| 2030 | 2. bis 8. Februar | 17. bis 22. April | 12. bis 16. April |
| 2031 | 22. bis 28. Januar | 6. bis 14. April | 2. bis 5. April |
| 2032 | 10. Februar, 11. Februar, 16. Februar | 20. März, 26. bis 29. März | 21. bis 25. März |
| 2033 | 30. Januar bis 5. Februar | 9. bis 18. April | 10. bis 14. März |
| 2034 | 18. bis 24. Februar | 2. bis 10. April | 28. Februar bis 4. März |
| 2035 | 7. bis 9. Februar | 18. bis 26. März | 17. bis 21. Februar |
| 2036 | 27. Januar bis 2. Februar | 5. bis 14. April | 6. bis 10. Februar |
| 2037 | 15. bis 20. Februar | 28. bis 31. März, 2. bis 6. April | 25. bis 29. Januar |

Fällt das Mondneujahr auf den Valentinstag, behält es seinen Vorabend und seinen ersten Tag, und der Valentinstag behält den 14. Februar. Der 1. April bleibt immer den Aprilscherzen, auch an Ostern.

Eid al-Adha wird vom Vortag bis drei Tage danach angezeigt, nach dem offiziellen saudischen Kalender. Je nach Land und Mondsichtung kann sich das Fest um einen Tag verschieben: Das Design deckt diese Abweichung ab. Fällt es auf Ostern, hat es Vorrang.

## Gut zu wissen

Die App schleust nichts in das Spiel ein, liest seinen Speicher nicht und spielt nicht für dich.

Deine Statistiken kommen vom LoL-Client und von der API des Spiels auf deinem PC. Allgemeine Statistiken kommen von [OP.GG](https://op.gg), nur wenn du sie aktivierst, und dein Name wird nie dorthin gesendet.

---

ModeurLolManager isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
