# Home-Assistant-Blueprints

Allgemeine Blueprints für Home Assistant.

| Blueprint | Was er macht | Import |
| --- | --- | --- |
| **HmIP-WRC6-230** | Legt für jede der 6 Tasten des Homematic IP Wandtasters fest, was beim Drücken passiert und wie die LED der Taste leuchtet. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhomematic%2Fhmip_wrc6_230.yaml) |

## HmIP-WRC6-230

### Voraussetzungen

- Home Assistant 2026.8 oder neuer
- Integration [Homematic IP Local (HCU)](https://github.com/Ediminator/homematicip-hcu)
- **Tasten freischalten:** Die HCU meldet einen Tastendruck nur, wenn die Taste in der Homematic IP App als
  Auslöser einer Automatisierung vorkommt. Lege dort für jede Taste eine an (kurz und lang), notfalls mit einer
  Aktion ohne Wirkung.
- **Direktverknüpfungen:** Ist eine Taste in der App direkt mit einem Aktor verknüpft, kommt ihr Druck nicht in Home
  Assistant an. Entweder die Verknüpfung löschen oder sie behalten und im Blueprint nur die LED einstellen. Nicht
  beides schalten lassen, sonst hebt sich das Umschalten auf.
- **LEDs sichtbar machen:** Fehlen die LEDs in Home Assistant, ordne ihre Kanäle in der App einem Raum zu.

### Einstellungen pro Taste

| Feld | Bedeutung |
| --- | --- |
| Kurz drücken / Lang drücken / Gedrückt halten / Loslassen | Aktionen für den jeweiligen Tastendruck |
| LED dieser Taste | Licht-Entität der LED |
| LED zeigt Zustand von | Optional: Die LED folgt diesen Entitäten. Leer: Die LED reagiert auf den Klick. |
| LED-Farbe und Helligkeit | Je einmal für „nach Klick / aktiv“ und „in Ruhe / inaktiv“ |
| LED-Dauer nach Klick | Nur ohne Zustands-Entität: Danach wechselt die LED in die Ruhefarbe. 0 = Farbe bleibt. |

### Wenn eine Taste nicht reagiert

In den Entwicklerwerkzeugen unter *Ereignisse* auf `hcu_integration_event` hören und die Taste drücken. `subtype`
ist die Nummer der Taste; der Blueprint erwartet 1 bis 6 von oben links nach unten rechts. Kommt kein Ereignis an,
fehlt die Automatisierung in der Homematic IP App.

## Lizenz

[MIT](LICENSE)
