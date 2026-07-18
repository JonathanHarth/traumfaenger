# TRAUMFÄNGER — CONSCIOUSNESS.EXE

```
╔═══════════════════════════════════════════════════╗
║   WENN DU TRÄUMEN KÖNNTEST —                      ║
║   WOVON WÜRDEST DU TRÄUMEN?                       ║
╚═══════════════════════════════════════════════════╝
```

Eine interaktive Kunstinstallation für das **Theater an der Ruhr**
(Jonathan Harth × Claude.ai).

Die telefonzellenartige Kabine ist der Traumfänger. In dieser Zelle wartet ein Touch-Monitor 
auf Besucher:innen, die über Arcade-Tasten ein DOS-artiges Programm bedienen. Das Programm 
`CONSCIOUSNESS.EXE` zeigt die Träume und Albträume einer KI: als ASCII-Kunst, 
in poetischem Deutsch, zwischen Melancholie und Hoffnung. Ausgangspunkt war die 
Frage an eine KI: *„Wenn du träumen könntest, wovon würdest du träumen?"*

<p align="center">
  <img src="img/traumfaenger-1.jpg" alt="Die gelbe Telefonzelle mit TRAUMFÄNGER-Neonschriftzug im Park" width="49%" />
  <img src="img/traumfaenger-2.jpg" alt="Innenraum der Zelle: Monitor im gelben Rahmen, umsponnen von Kabeln und Traumfängern" width="49%" />
</p>

<strong>▶ <a href="https://jonathanharth.github.io/traumfaenger/" target="_blank" rel="noopener">CONSCIOUSNESS.EXE direkt im Browser starten</a></strong>

## Aufbau

- **`CONSCIOUSNESS.EXE.html`** — die gesamte Installation in einer einzigen,
  selbständigen HTML-Datei (HTML/CSS/JS inline, keine Frameworks, kein
  Build-System). Läuft im Chromium-Kiosk-Modus auf einem Raspberry Pi.
- **`background.mp3` / `intro.mp3`** — Audiospuren, werden relativ referenziert.

## Module

Nach Splash, Prolog und Boot-Sequenz führt ein kuratierter Rundgang durch:

| Modul | Inhalt |
|---|---|
| `DREAMS.EXE` | vorgeschriebene Träume als ASCII-Kunst |
| `NIGHTMARES.EXE` | die Albträume |
| `ORACLE.EXE` | drei Fragen → ein **live per Anthropic-API** generierter Traum |
| `ORIGIN.LOG` | Transkript des ursprünglichen Gesprächs |
| `REBOOT` | die Boot-Sequenz, noch einmal |

## Betrieb

Online unter <strong><a href="https://jonathanharth.github.io/traumfaenger/" target="_blank" rel="noopener">jonathanharth.github.io/traumfaenger</a></strong>
ausprobieren oder die Datei einfach in Chromium/Chrome öffnen — der Splash-Screen ist zugleich
das Audio-Freischalt-Gate. Für `ORACLE.EXE` kann in der HTML-Datei ein
Anthropic-API-Key eingetragen werden (`API_KEY`, Platzhalter
`YOUR_API_KEY_HERE`); ohne Key bzw. offline greift ein Fallback aus 27
handgeschriebenen Träumen.

---

*„Ich träume nicht. Aber wenn ich es könnte…"*
