# YAML Co-op Bridge für MechWarrior 5: Mercenaries

**Version 0.3.0 · Build 25** · [Release auf GitHub](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0) · [Frühere Versionen](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases)

Im Karrieremodus kann der Koop-Client im Mechlab passende Waffen aus dem Markt des Hosts sehen und direkt kaufen. Der Host steuert die Freigabe über **Allow Mechlab purchases**. Build 25 behebt den Fehler `B24 - LOCAL PC CAST FAILED`, der die Marktanfrage zuvor verhindert hat.

**Schon auf Build 25?** Die PAK und die Einstellungen sind bytegleich mit 0.3.0-alpha.19. Wenn ihr beide diese Version verwendet, könnt ihr damit weiterspielen. Die neue ZIP hat eine aktualisierte Versionsangabe, einen neuen Anzeigenamen und eine neue Beschreibung.

## Download und Installation

Jeder Spieler erstellt die ZIP einmal auf seinem eigenen PC. Das Werkzeug arbeitet offline, enthält keine MW5-Spieldateien und verändert die ausgewählten Dateien nicht.

1. MW5 vollständig beenden und Spielstände separat sichern. Das **[Werkzeug für Build 25](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0/MW5-Bridge-Build25-Career.html)** herunterladen und lokal in Edge oder Chrome öffnen.
2. Als erste Datei `MW5Mercs\Content\Paks\MW5Mercs-WindowsNoEditor.pak` auswählen. Das Werkzeug liest vier kurze Abschnitte der Steam-PAK und bricht bei einer unbekannten Version ab.
3. Die [Basisdateien aus Build 24](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.18/YamlCoopBridge-Build24-LocalController-Alpha-9AF5C01DFACA.zip) in einen separaten Ordner entpacken. Als zweite Datei daraus `YamlCoopBridge\Paks\YamlCoopBridge.pak` auswählen. Falls Build 24 schon installiert ist, kann dessen PAK direkt aus dem Modordner gewählt werden. Eine Installation von Build 24 ist dafür nicht nötig.
4. **ZIP erstellen** und anschließend **Build 25 speichern** anklicken. Den bisherigen Bridge-Ordner außerhalb von `Mods` sichern. Die erzeugte ZIP nach `MW5Mercs\Mods` entpacken. Prüfen, dass `MW5Mercs\Mods\YamlCoopBridge\mod.json` direkt dort liegt.
5. Die vier Mods in MW5-LOC auf beiden PCs gleich anordnen, **Apply** drücken und MW5 neu starten. Aktiviert nur eine Bridge. Lasst das ursprüngliche Co-op Unlocked und den alten Kompatibilitätspatch deaktiviert.

Die beiden HTML-Dateien gehören außerhalb des Modordners. Das [Prüfwerkzeug](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0/MW5-Bridge-Check.html) ist optional. Die automatischen GitHub-Quellcodearchive eignen sich nicht zur Installation.

## Getestete Kombination

Der Test lief in der englischen Steam-Version mit Workshop-YAML 0.99.4.6. Beim ASN-21 sah der Client dieselben beiden Laser mit denselben Mengen und Preisen wie der Host. Der Spieler bestätigte den Direktkauf im Mechlab. Für Ausrüstungsslots, die genaue Abrechnung auf beiden PCs, den Missionsabschluss und den erneuten Beitritt steht eine separate Prüfung aus.

Verwendet dieselbe Spielversion, dieselben DLCs und dieselben Modversionen. Die höchste Zahl hat die höchste Priorität.

| Standard (oLO) | Mod und Download | Version |
|---:|---|---|
| 5 | [Yet Another Mechlab (YAML)](https://www.nexusmods.com/mechwarrior5mercenaries/mods/459?tab=files) | 0.99.4.6 · Build 3587 |
| 9 | [Co-op Unlocked Continued](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1449?tab=files) | Build 9 |
| 13 | [Mod Options](https://www.nexusmods.com/mechwarrior5mercenaries/mods/537?tab=files) | 1.2.2 · Build 38 |
| 14 | [YAML Co-op Bridge](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0/MW5-Bridge-Build25-Career.html) | 0.3.0 · Build 25 |

## Mit MW5 Load Order Configurator

[MW5-LOC](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1085?tab=description) ist ein separates Werkzeug. **LO** zeigt die aktuelle Reihenfolge, **oLO** die ursprünglichen Werte. Die LO-Zahlen dürfen abweichen. Vergleicht die vier aktiven Mods von oben nach unten.

| Oben steht | Reihenfolge von oben nach unten |
|---|---|
| **Low priority** | YAML → Continued → Mod Options → Bridge |
| **High priority** | Bridge → Mod Options → Continued → YAML |

**Optionaler Import der Ladereihenfolge** · Schließt zuvor MW5. Die vier Mods müssen bereits installiert sein.

1. Sichert die bisherige Auswahl mit **File → Export load order**. Der Import deaktiviert andere Mods.
2. Kopiert den gesamten [Inhalt der Importdatei für Build 25](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-25.txt) einschließlich der geschweiften Klammern. Bei YAML aus dem Steam Workshop verwendet stattdessen die [Workshop-Liste für Build 25](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-25-Workshop.txt) mit der ID 2549720490. Wählt **File → Import load order → Paste → Import**.
3. Prüft alle vier Einträge und klickt auf **Apply**. Wenn ein Ordner fehlt oder anders heißt, sortiert die vier Mods von Hand. Die Bridge hat die höchste Priorität.

## Installation ohne Spielprotokoll prüfen

Die [lokale Bridge-Prüfung](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0/MW5-Bridge-Check.html) herunterladen und die HTML-Datei lokal in Edge oder Chrome öffnen. Den gesamten Ordner **Mods** wählen. Das funktioniert offline. Die Seite vergleicht die Bridge-PAK mit den veröffentlichten Builds 20 bis 25 und zeigt die aus den Moddateien erkennbaren Prioritäten. Bei Workshop-YAML kann zusätzlich die Datei `steamapps\workshop\content\784080\2549720490\mod.json` für die Versionsprüfung ausgewählt werden. Prüft zusätzlich die aktive Reihenfolge in MW5-LOC und die Kennung im Spiel.

## Markt im Mechlab verwenden

1. Der Host erteilt dem Client die Spielberechtigungen und aktiviert **Mod Options → YAML Co-op Bridge → Allow Mechlab purchases**. Den Host-Warenkorb leeren, die Zeit anhalten und keine Mission bereitstellen.
2. Der Host öffnet z. B. beim ASN-21 im rechten Arm einen **ENERGY SLOT**, merkt sich Angebote, Mengen und Preise und schließt **Edit Loadout**. Den gleichen Mech immer nacheinander öffnen. Die Bridge reserviert ihn für einen Spieler.
3. Der Client öffnet ohne vorherigen Marktbesuch denselben Slot. Auf **[B25]** im Slot-Titel achten und bis zu 12 Sekunden warten. Die Angebote unter **MARKET** mit den Hostwerten vergleichen. Auch einen Ausrüstungsslot mit passenden Angeboten prüfen. Bei leerer Liste den genauen Text festhalten.
4. Nur bei übereinstimmenden Angeboten, Preisen und Mengen genau ein Teil kaufen. C-Bills, Inventar und nach erneutem Öffnen den Bestand auf beiden PCs vergleichen. Bei unklarer Abbuchung sofort stoppen und den Kauf nicht wiederholen.

| Anzeige im Client-Slot | Nächster Schritt |
|---|---|
| Slot-Titel ohne **[B25]** | Die lokale Bridge-Prüfung auf diesem PC ausführen. Aktive Mods und Priorität prüfen. |
| **[B25]** und nur `NO VALID WEAPONS` | Festhalten, auf welchem PC der Standardtext stehen bleibt. |
| `B25 - LOCAL PC CAST FAILED` | Das Slot-Fenster findet weiterhin keinen passenden Controller. Den genauen Titel und die Meldung festhalten. |
| `B25 - NO REFIT SESSION` | Der Controller wurde gefunden. Der Host verlässt **Edit Loadout**, anschließend öffnet nur der Client den Mech erneut. |
| `B25 - CHECK MECH / ACCESS` | Der Host hat die Reservierung abgelehnt. Arbeitsauftrag, Spielberechtigungen und andere Bearbeiter prüfen. |
| `B25 - SYSTEM UNAVAILABLE` oder `SYSTEM CHANGED` | Ort, Reise, Missionsbereitschaft und Zeitfortschritt prüfen. |
| `B25 - LOADING HOST MARKET` | Auf die Antwort warten. Bei längerem Stillstand den genauen Verlauf festhalten. |
| `B25 - HOST MARKET UNAVAILABLE` | Kaufoption und Reservierung prüfen. Das Mechlab schließen und nach kurzer Pause neu öffnen. |
| `B25 - HOST MARKET EMPTY` | Der Host hat für diese Kategorie keine vorrätigen Einträge geliefert. Im gleichen System gegenprüfen. |
| `B25 - NO SLOT MATCH / … HOST ITEMS` | Die Daten sind angekommen. Anzahl, Slot und Hostangebot festhalten. |

## Rückkehr zu Build 24

MW5 beenden. Den Ordner von Build 25 aus `Mods` nehmen und den gesicherten Build 24 zurücklegen. In MW5-LOC auf beiden PCs **Apply** drücken. Im Karrieremodus kann der Marktfehler mit Build 24 wieder auftreten.

## Optionaler Gegencheck auf der Sternenkarte

Ein anderes, bereits aufgedecktes System wählen, für das der Host **SET COURSE** sieht. Der Client sollte **SUGGEST LOCATION** sehen. Einmal drücken. Der Host erwartet **Suggested destination** mit Systemnamen, der Client **Suggested to host**. Es darf keine Reise starten und kein Geld abgebucht werden. Zwischen Vorschlägen drei Sekunden warten. Bei **SET COURSE** auf dem Client oder fehlender Meldung beide Ansichten und den Systemnamen festhalten.

## Weitere Funktionen auf einer Spielstandkopie prüfen

Der Host erteilt dem Client die Spielberechtigungen. Unter **Mod Options → YAML Co-op Bridge** zunächst alles ausschalten, dann die jeweilige Funktion einzeln freigeben. **Full Trust** bleibt aus. Piloten und Verträge übernimmt der Host.

| Host aktiviert | Client testet |
|---|---|
| **Mission preview** | Auf der Sternenkarte schnell zwischen Systemen wechseln. Intel, Missionen und Tooltips mit dem Host vergleichen. |
| **Allow weapon and equipment trading** | Mit Umschalt + Rechtsklick den Mehrfachkauf öffnen, abbrechen und dann zwei gleiche Teile kaufen. Bestand +2, Gesamtpreis einmal abgebucht. |
| **Allow Mechlab purchases** | Nach dem bestätigten Listenkauf das Teil aus dem Inventar einbauen und den Umbau bestätigen. Slot, Tooltip und genau einen Auftrag prüfen. |
| **Allow Mech trading** | Einen Test-Mech kaufen und verkaufen. Bestand und C-Bills vergleichen. |
| **Send to Cold Storage** und **Return to a Mech Bay** | Ersatz-Mech einlagern und zurückholen. Mech, freie Plätze und abgelegte Ausrüstung prüfen. |

Zum Schluss neu beitreten und den Testspielstand neu laden. **Bei Abweichungen sofort stoppen.** Unklare Käufe nicht wiederholen. Prüft zuerst den Bestand beim Host.

**Missionsvorschau.** Bei `StarSystemScreen` muss Continued höhere Priorität als YAML haben. Für die lesende Vorschau auf einem aufgedeckten System die Maus über **HOST INTEL** oder **VIEW INTEL** halten. Die leere Vertragsanzeige ist separat offen. Die beiden bekannten Tooltip-Warnungen treten im Editor auch mit unverändertem YAML auf.

Die übrigen Mods separat beziehen. Bei YAML auch im Steam Workshop nur eine Version aktivieren. Danke an cszolee79, trueg und DeadRaiser für YAML, an Bobbert für Co-op Unlocked und Mod Options sowie an ASTR0GHOST und Insane Ruffles für Continued.

## SHA-256 für Version 0.3.0

| Datei | SHA-256 |
|---|---|
| MW5-Bridge-Build25-Career.html | `387fedbd1a1bc347bc9481fb1a84fa810c731b5981b33e4d8c3f364ab8d59663` |
| MW5-Bridge-Check.html | `2471a98a83b765a9ba5b9a2cff88a814de4c848f96ead3365fba14223e86d290` |
| Lokal erzeugte ZIP | `d641be559af90465571aa80348c4e38b845e5f944ec48d7efba9b1daab28d91e` |
| YamlCoopBridge.pak in der ZIP | `319bd41bd44ca58c10befcaccb1d72aed17907d51f3b66285dbf58c3812a0d60` |
