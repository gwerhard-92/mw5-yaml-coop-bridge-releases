# YAML Co-op Bridge für MechWarrior 5: Mercenaries

**[Build 21 herunterladen (ZIP)](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.15/YamlCoopBridge-Build21-Mechlab-YAML-0.99.4.5-Alpha-8D06463D5188.zip)** · [Release und Prüfsumme](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.15) · [Zurück zu Build 20](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.14)

**Build 21 für den Koop-Test.** Die Mechlab-Marktliste des Clients nutzt jetzt die Angebote von Co-op Unlocked Continued. Der Host prüft jeden Direktkauf. 305 Offline-Tests im Paketlauf bestanden. Die Anzeige und der Direktkauf auf zwei PCs sind noch offen. Sichert eure Spielstände und verwendet eine entbehrliche Testkampagne.

**Wechsel von Build 20.** Beide Spiele schließen. Den bisherigen Ordner `YamlCoopBridge` aus `Mods` verschieben und die neue ZIP auf beiden PCs komplett entpacken. Keine Builds mischen. Die drei übrigen Mods und ihre Reihenfolge bleiben gleich.

## Auf beiden PCs installieren

Nutzt dieselbe englische Spielversion und dieselben DLCs. Aktiviert für den ersten Test nur diese vier Mods. Die höchste Zahl lädt zuletzt.

| Standard (oLO) | Mod und Download | Version |
|---:|---|---|
| 5 | [Yet Another Mechlab (YAML)](https://www.nexusmods.com/mechwarrior5mercenaries/mods/459?tab=files) | 0.99.4.5 · Build 3581 |
| 9 | [Co-op Unlocked Continued](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1449?tab=files) | Build 9 |
| 13 | [Mod Options](https://www.nexusmods.com/mechwarrior5mercenaries/mods/537?tab=files) | 1.2.2 · Build 38 |
| 14 | [YAML Co-op Bridge](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.15/YamlCoopBridge-Build21-Mechlab-YAML-0.99.4.5-Alpha-8D06463D5188.zip) | 0.3.0-alpha.15 · Build 21 |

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
2. Kopiert den gesamten [Inhalt der Importdatei für Build 21](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-21.txt) einschließlich der geschweiften Klammern. Wählt **File → Import load order → Paste → Import**.
3. Prüft alle vier Einträge und klickt auf **Apply**. Wenn ein Ordner fehlt oder anders heißt, sortiert die vier Mods von Hand. Die Bridge hat die höchste Priorität.

## Zuerst die Mechlab-Liste prüfen

1. Der Host gibt dem Client Mechlab-Zugriff und aktiviert **Mod Options → YAML Co-op Bridge → Allow Mechlab purchases**. Den Host-Warenkorb leeren und die Zeit anhalten.
2. Im selben System direkt nach dem Beitritt beim Client **Edit Loadout** öffnen. Ist die Marktliste gefüllt? Auch einen passenden Hardpoint prüfen. Falls die Liste leer bleibt, den normalen Waffenmarkt öffnen, auf Preise warten und das Mechlab erneut öffnen. Die beiden Beobachtungen getrennt festhalten.
3. Ein passendes, vorrätiges Teil derselben Stufe auf beiden PCs suchen. Einen Kauf aus der Liste auslösen. C-Bills und Inventar vergleichen. Der Listenkauf legt das Teil ins Inventar. Am Hardpoint kann der Client zusätzlich den Einbau auslösen. Bei unklarer Abbuchung sofort stoppen und nicht erneut kaufen.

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

**Offene Punkte.** Build 21 ändert die Sternenkarte und Vertragsanzeige nicht. Falls der Client nur **SET COURSE** sieht, prüft die aktive LO. Bei `StarSystemScreen` muss Continued höhere Priorität als YAML haben. Für die lesende Missionsvorschau auf einem aufgedeckten System die Maus über **HOST INTEL** oder **VIEW INTEL** halten. Die beiden bekannten Tooltip-Warnungen treten im Editor auch mit unverändertem YAML auf.

Die drei übrigen Mods separat über Nexus beziehen. Danke an cszolee79, trueg und DeadRaiser für YAML, an Bobbert für Co-op Unlocked und Mod Options sowie an ASTR0GHOST und Insane Ruffles für Continued.
