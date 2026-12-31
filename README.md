# YAML Co-op Bridge für MechWarrior 5: Mercenaries

**[Build 24 herunterladen (ZIP)](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.18/YamlCoopBridge-Build24-LocalController-Alpha-9AF5C01DFACA.zip)** · [Release und Prüfsumme](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.18) · [Build 23](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.17) · [Build 22](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.16) · [Build 21](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.15) · [Build 20](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.14)

**Build 24 · Vorabversion für den Koop-Test**

Bei `B23 - NO PLAYER CONTROLLER` brach der Client im Mechlab vor der Anzeige der Angebote ab. Build 24 fragt den lokalen Controller von MW5 ab. Auf beiden PCs sollte **[B24]** vor dem Slot-Titel stehen. Die Kaufprüfung beim Host und die Sternenkarte bleiben unverändert.

Die PAK basiert auf Build 23. Zwei von 30 Dateien wurden ohne neuen Editorlauf angepasst. Die Offline-Prüfung umfasst 14 Controller-Aufrufe und 232 YAML-Funktionssignaturen. Der Test im Spiel steht aus. Verwendet eine entbehrliche Spielstandkopie und auf beiden PCs dieselben Versionen. Das Paket basiert auf YAML 0.99.4.5 (3581). Die Kompatibilität mit 0.99.4.6 (3587) ist im Spiel noch offen.

**SHA-256 der ZIP** `484AE659763F1D7D760B90A0FF811C9E8FE5A50D139D9FF1855B43B5FF309E06`

## Auf beiden PCs installieren

Nutzt dieselbe englische Spielversion und dieselben DLCs. Aktiviert für den ersten Test nur diese vier Mods. Die höchste Zahl lädt zuletzt.

| Standard (oLO) | Mod und Download | Version |
|---:|---|---|
| 5 | [Yet Another Mechlab (YAML)](https://www.nexusmods.com/mechwarrior5mercenaries/mods/459?tab=files) | 0.99.4.5 · Build 3581 |
| 9 | [Co-op Unlocked Continued](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1449?tab=files) | Build 9 |
| 13 | [Mod Options](https://www.nexusmods.com/mechwarrior5mercenaries/mods/537?tab=files) | 1.2.2 · Build 38 |
| 14 | [YAML Co-op Bridge](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.18/YamlCoopBridge-Build24-LocalController-Alpha-9AF5C01DFACA.zip) | 0.3.0-alpha.18 · Build 24 |

1. Öffnet im Spiel unter **Mods** den Modordner und beendet MW5. Verschiebt alte Bridge-Ordner aus `Mods`. Lasst das ursprüngliche Co-op Unlocked und den alten Kompatibilitätspatch deaktiviert.
2. Entpackt die Spielpakete jeweils in einen eigenen Ordner. Prüft den Pfad `Mods\YamlCoopBridge\mod.json`. Quellarchive und Editor braucht ihr nicht.
3. Aktiviert die Mods in eurem Modmanager oder im Spiel. Prüft die Reihenfolge auf beiden PCs und startet MW5 neu.

## Mit MW5 Load Order Configurator

[MW5-LOC](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1085?tab=description) ist ein separates Werkzeug. **LO** zeigt die aktuelle Reihenfolge, **oLO** die ursprünglichen Werte. Die LO-Zahlen dürfen abweichen. Vergleicht die vier aktiven Mods von oben nach unten.

| Oben steht | Reihenfolge von oben nach unten |
|---|---|
| **Low priority** | YAML → Continued → Mod Options → Bridge |
| **High priority** | Bridge → Mod Options → Continued → YAML |

**Optionaler Import für den Koop-Test** · Schließt zuvor MW5. Die vier Mods müssen bereits installiert sein.

1. Sichert die bisherige Auswahl mit **File → Export load order**. Der Import deaktiviert andere Mods.
2. Kopiert den gesamten [Inhalt der Importdatei für Build 24](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-24.txt) einschließlich der geschweiften Klammern. Bei YAML aus dem Steam Workshop verwendet stattdessen die [Workshop-Liste für Build 24](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-24-Workshop.txt) mit der ID 2549720490. Wählt **File → Import load order → Paste → Import**.
3. Prüft alle vier Einträge und klickt auf **Apply**. Wenn ein Ordner fehlt oder anders heißt, sortiert die vier Mods von Hand. Die Bridge hat die höchste Priorität.

## Installation ohne Spielprotokoll prüfen

Die [lokale Bridge-Prüfung](MW5-Bridge-Check.html) auf GitHub mit **Download raw file** herunterladen und die HTML-Datei lokal in Edge oder Chrome öffnen. Den gesamten Ordner **Mods** wählen. Das funktioniert offline. Die Seite vergleicht die Bridge-PAK mit den veröffentlichten Builds 20 bis 24 und zeigt die aus den Moddateien erkennbaren Prioritäten. Bei Workshop-YAML kann zusätzlich die Datei `steamapps\workshop\content\784080\2549720490\mod.json` für die Versionsprüfung ausgewählt werden. Prüft zusätzlich die aktive Reihenfolge in MW5-LOC und die Kennung im Spiel.

## Mechlab testen

1. Der Host erteilt dem Client die Spielberechtigungen und aktiviert **Mod Options → YAML Co-op Bridge → Allow Mechlab purchases**. Den Host-Warenkorb leeren, die Zeit anhalten und keine Mission bereitstellen.
2. Der Host öffnet z. B. beim ASN-21 im rechten Arm einen **ENERGY SLOT**, merkt sich Angebote, Mengen und Preise und schließt **Edit Loadout**. Den gleichen Mech immer nacheinander öffnen. Die Bridge reserviert ihn für einen Spieler.
3. Der Client öffnet ohne vorherigen Marktbesuch denselben Slot. Auf **[B24]** im Slot-Titel achten und bis zu 12 Sekunden warten. Die Angebote unter **MARKET** mit den Hostwerten vergleichen. Auch einen Ausrüstungsslot mit passenden Angeboten prüfen. Bei leerer Liste den genauen Text festhalten.
4. Nur bei übereinstimmenden Angeboten, Preisen und Mengen genau ein Teil kaufen. C-Bills, Inventar und nach erneutem Öffnen den Bestand auf beiden PCs vergleichen. Bei unklarer Abbuchung sofort stoppen und den Kauf nicht wiederholen.

| Anzeige im Client-Slot | Nächster Schritt |
|---|---|
| Slot-Titel ohne **[B24]** | Die lokale Bridge-Prüfung auf diesem PC ausführen. Aktive Mods und Priorität prüfen. |
| **[B24]** und nur `NO VALID WEAPONS` | Festhalten, auf welchem PC der Standardtext stehen bleibt. |
| `B24 - LOCAL PC CAST FAILED` | Das Slot-Fenster findet weiterhin keinen passenden Controller. Den genauen Titel und die Meldung festhalten. |
| `B24 - NO REFIT SESSION` | Der Controller wurde gefunden. Der Host verlässt **Edit Loadout**, anschließend öffnet nur der Client den Mech erneut. |
| `B24 - CHECK MECH / ACCESS` | Der Host hat die Reservierung abgelehnt. Arbeitsauftrag, Spielberechtigungen und andere Bearbeiter prüfen. |
| `B24 - SYSTEM UNAVAILABLE` oder `SYSTEM CHANGED` | Ort, Reise, Missionsbereitschaft und Zeitfortschritt prüfen. |
| `B24 - LOADING HOST MARKET` | Auf die Antwort warten. Bei längerem Stillstand den genauen Verlauf festhalten. |
| `B24 - HOST MARKET UNAVAILABLE` | Kaufoption und Reservierung prüfen. Das Mechlab schließen und nach kurzer Pause neu öffnen. |
| `B24 - HOST MARKET EMPTY` | Der Host hat für diese Kategorie keine vorrätigen Einträge geliefert. Im gleichen System gegenprüfen. |
| `B24 - NO SLOT MATCH / … HOST ITEMS` | Die Daten sind angekommen. Anzahl, Slot und Hostangebot festhalten. |

## Sternenkarte testen

Ein anderes, bereits aufgedecktes System wählen, für das der Host **SET COURSE** sieht. Der Client sollte **SUGGEST LOCATION** sehen. Einmal drücken. Der Host erwartet **Suggested destination** mit Systemnamen, der Client **Suggested to host**. Es darf keine Reise starten und kein Geld abgebucht werden. Zwischen Vorschlägen drei Sekunden warten. Bei **SET COURSE** auf dem Client oder fehlender Meldung beide Ansichten und den Systemnamen festhalten.

## Koop-Kurztest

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

Die drei übrigen Mods separat über Nexus beziehen. Danke an cszolee79, trueg und DeadRaiser für YAML, an Bobbert für Co-op Unlocked und Mod Options sowie an ASTR0GHOST und Insane Ruffles für Continued.
