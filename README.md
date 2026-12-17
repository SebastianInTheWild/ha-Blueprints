# Home-Assistant-Blueprints

Allgemeine Blueprints für Home Assistant.

| Blueprint | Was er macht | Import |
| --- | --- | --- |
| **HmIP-WRC6-230** | Legt für jede der 6 Tasten des Homematic IP Wandtasters fest, was beim Drücken passiert und wie die LED der Taste leuchtet. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhomematic%2Fhmip_wrc6_230.yaml) |
| **Rollläden nach Jahreszeit** | Öffnet und schließt Rollläden je Jahreszeit, getrennt nach Mo–Fr und Sa/So, nach Uhrzeit oder Sonnenstand, mit Aussperr- und Hitzeschutz. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-Blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcover%2Frolllaeden_jahreszeiten.yaml) |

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

## Rollläden nach Jahreszeit

### Voraussetzungen

- Home Assistant 2026.8 oder neuer (getestet mit 2026.12)
- Integration [Jahreszeit](https://www.home-assistant.io/integrations/season/) (`sensor.season`)

### Einstellungen

Oben werden die Rollläden gewählt (einzeln oder per Bereich, Etage, Label). Eine Rollladen-Gruppe zählt als ein
Rollladen; ihre Mitglieder lassen sich nicht einzeln ausnehmen.

| Feld | Bedeutung |
| --- | --- |
| Nie automatisch öffnen / schließen | Einzelne Rollläden vom Öffnen bzw. Schließen ausnehmen |
| Feiertagskalender | An Tagen mit Eintrag gelten die Zeiten für Sa/So. Der Kalender darf nur freie Tage enthalten |

Je Jahreszeit:

| Feld | Bedeutung |
| --- | --- |
| Höhe beim Öffnen / Schließen | Für alle Rollläden gleich (100 % = ganz offen) |
| Auslöser (Mo–Fr und Sa/So, Öffnen und Schließen) | Uhrzeit, Sonnenaufgang bzw. Sonnenuntergang, „Nicht öffnen“ bzw. „Nicht schließen“ |
| Uhrzeit | Gilt beim Auslöser Uhrzeit |
| Versatz | Gilt beim Auslöser Sonnenstand, negativ = vorher |

### Frühestens / spätestens

Gilt bei Zeitpunkten mit Sonnenstand und ist je Jahreszeit, Öffnen/Schließen und Mo–Fr/Sa/So einzeln einstellbar.
Beispiel: Öffnen bei Sonnenaufgang, aber nicht vor 06:30 Uhr. `00:00` bei „frühestens“ und `23:59` bei
„spätestens“ heißen: keine Grenze.

### Aussperrschutz

Je Tür ein Eintrag aus Rollladen und Türkontakt. Ist der Kontakt offen oder nicht erreichbar, fährt dieser
Rollladen nicht nach unten. Er wird **nicht nachgeholt**, wenn die Tür später geschlossen wird. Der Schutz prüft nur
beim Start der Fahrt: Wird die Tür während der Fahrt geöffnet, stoppt der Rollladen nicht.

### Hitzeschutz

Ist es wärmer als die eingestellte Temperatur und steht die Sonne im gewählten Bereich, fahren die gewählten
Rollläden auf die Hitzeschutz-Höhe (mindestens 10 %, nie ganz zu). Verlässt die Sonne den Bereich oder wird es 2 Grad
kühler, fahren sie wieder auf die Öffnungshöhe der Jahreszeit.

- Geschlossene Rollläden bleiben zu; von Hand verstellte werden nicht wieder hochgefahren.
- Liegt die Schließhöhe der Jahreszeit nahe der Hitzeschutz-Höhe (±3 %), wird nicht wieder hochgefahren.
- Es gibt einen Himmelsrichtungs-Bereich pro Automation. Für eine zweite Hausseite eine zweite Automation anlegen,
  mit anderen Rollläden.

Ein verpasster Zeitpunkt (z. B. während eines Neustarts) wird nicht nachgeholt.

## Lizenz

[MIT](LICENSE)
