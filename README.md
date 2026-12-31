# YAML Co-op Bridge für MechWarrior 5: Mercenaries

**[Build 20 herunterladen (ZIP)](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.14/YamlCoopBridge-Phase2-YAML-0.99.4.5-Alpha-6A55ADEB64B3.zip)** · [Release und Prüfsumme](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/tag/v0.3.0-alpha.14)

**Alpha für zwei PCs.** 282 Offline-Tests bestanden. Der Multiplayer-Test steht aus. Sichert eure Spielstände und startet eine neue Testkampagne. Lasst eure gemeinsame Kampagne geschlossen.

## Auf beiden PCs installieren

Nutzt dieselbe englische Spielversion und dieselben DLCs. Aktiviert für den ersten Test nur diese vier Mods. Die höchste Zahl lädt zuletzt.

| Standard (oLO) | Mod und Download | Version |
|---:|---|---|
| 5 | [Yet Another Mechlab (YAML)](https://www.nexusmods.com/mechwarrior5mercenaries/mods/459?tab=files) | 0.99.4.5 · Build 3581 |
| 9 | [Co-op Unlocked Continued](https://www.nexusmods.com/mechwarrior5mercenaries/mods/1449?tab=files) | Build 9 |
| 13 | [Mod Options](https://www.nexusmods.com/mechwarrior5mercenaries/mods/537?tab=files) | 1.2.2 · Build 38 |
| 14 | [YAML Co-op Bridge](https://github.com/gwerhard-92/mw5-yaml-coop-bridge-releases/releases/download/v0.3.0-alpha.14/YamlCoopBridge-Phase2-YAML-0.99.4.5-Alpha-6A55ADEB64B3.zip) | 0.3.0-alpha.14 · Build 20 |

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
2. Kopiert den gesamten [Inhalt der Importdatei](https://raw.githubusercontent.com/gwerhard-92/mw5-yaml-coop-bridge-releases/main/MW5-LOC-Build-20.txt) einschließlich der geschweiften Klammern. Wählt **File → Import load order → Paste → Import**.
3. Prüft alle vier Einträge und klickt auf **Apply**. Wenn ein Ordner fehlt oder anders heißt, sortiert die vier Mods von Hand. Die Bridge hat die höchste Priorität.

## Koop-Kurztest

Der Host erteilt dem Client die Spielberechtigungen. Unter **Mod Options → YAML Co-op Bridge** zunächst alles ausschalten, dann die jeweilige Funktion einzeln freigeben. **Full Trust** bleibt aus. Piloten und Verträge übernimmt der Host.

| Host aktiviert | Client testet |
|---|---|
| **Mission preview** | Auf der Sternenkarte schnell zwischen Systemen wechseln. Intel, Missionen und Tooltips mit dem Host vergleichen. |
| **Allow weapon and equipment trading** | Mit Umschalt + Rechtsklick den Mehrfachkauf öffnen, abbrechen und dann zwei gleiche Teile kaufen. Bestand +2, Gesamtpreis einmal abgebucht. |
| **Allow Mechlab purchases** | Eine Waffe direkt kaufen, einbauen und Umbau bestätigen. Slot, Tooltip und genau einen Auftrag prüfen. |
| **Allow Mech trading** | Einen Test-Mech kaufen und verkaufen. Bestand und C-Bills vergleichen. |
| **Send to Cold Storage** und **Return to a Mech Bay** | Ersatz-Mech einlagern und zurückholen. Mech, freie Plätze und abgelegte Ausrüstung prüfen. |

Zum Schluss neu beitreten und den Testspielstand neu laden. **Bei Abweichungen sofort stoppen.** Unklare Käufe nicht wiederholen. Prüft zuerst den Bestand beim Host.

Bekannter Prüfpunkt sind Waffen- und Ausrüstungs-Tooltips. Der Editor meldet dazu zwei Warnungen auch mit unverändertem YAML.

Die drei übrigen Mods separat über Nexus beziehen. Danke an cszolee79, trueg und DeadRaiser für YAML, an Bobbert für Co-op Unlocked und Mod Options sowie an ASTR0GHOST und Insane Ruffles für Continued.
