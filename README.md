# Einkaufsliste auf dem Mini-Bluetooth-Drucker

*Print your Home Assistant shopping list on a cheap Bluetooth pocket printer: switch the printer on, the slip comes out, the items are ticked off. The guide is in German.*

Drucker einschalten, der Einkaufszettel kommt heraus, und die gedruckten Artikel sind in Home Assistant abgehakt.

<img src="docs/zettel.png" alt="Beispielzettel mit Kästchen, Mengen und eingerückten Folgezeilen" width="260">

- Druckt automatisch beim Einschalten des Druckers oder auf Knopfdruck
- Hakt nur ab, was wirklich gedruckt wurde. Klappt der Druck nicht, bleibt die Liste unverändert
- Mengen aus Rezepten kommen mit, zum Beispiel aus Cookidoo
- Meldung aufs Handy mit dem Knopf „Nochmal drucken“
- Weitere Listen (To-dos) lassen sich unten auf den Zettel drucken

## Was du brauchst

- **Drucker:** Crafts&Co 4777 „Mini Pocket Printer“, zum Beispiel [bei Action](https://www.action.com/de-de/p/3210817/crafts-co-kabelloser-mini-drucker/). In der Bluetooth-Liste heißt er `CRAFTS&CO|4777_BLE`, die Handy-App dazu ist „Fichero“. Andere Bluetooth-LE-Drucker der Integration können auch gehen, getestet ist nur dieser.
- **Home Assistant** ab 2026.9 mit Bluetooth in Reichweite des Druckers
- **Eine Einkaufsliste** als To-do-Liste in Home Assistant, zum Beispiel die eingebaute Einkaufsliste oder Cookidoo
- Für den Druck beim Einschalten: die Integration [Bermuda BLE Trilateration](https://github.com/agittins/bermuda)
- Für die Meldung: die Home-Assistant-App auf dem Handy

## Einrichten

### 1. Drucker-Integration installieren

Der Crafts&Co 4777 braucht [diese angepasste Version](https://github.com/dominguez-posh/ha-escpos-thermal-printer) von „ESC/POS Thermal Printer“. Mit dem Original 1.4.0 kann er mitten im Druck hängen bleiben und rot blinken.

1. Ist das Original schon installiert, entferne zuerst den Drucker und dann die Integration.
2. Füge im Marketplace (früher HACS) `https://github.com/dominguez-posh/ha-escpos-thermal-printer` als eigenes Repository vom Typ „Integration“ hinzu.
3. Installiere es und starte Home Assistant neu.

### 2. Drucker hinzufügen

1. Schalte den Drucker ein und trenne ihn von der Handy-App. Er nimmt nur eine Verbindung gleichzeitig an.
2. Öffne „Einstellungen“ → „Geräte & Dienste“ → „Integration hinzufügen“ → „ESC/POS Thermal Printer“.
3. Verbindungsart: **Bluetooth Low Energy (BLE)**.
4. Druckerprofil: **Crafts&Co Fichero Mini Pocket Printer (4777)**. Wähle darunter dein Gerät aus.

### 3. Liste für den letzten Zettel anlegen

Füge die Integration „Lokale To-do-Liste“ hinzu und nenne die Liste „Letzter Einkaufszettel“. Sie merkt sich den letzten Zettel für das Nachdrucken. Ihr Inhalt wird bei jedem Druck ersetzt, nimm also keine Liste, die du sonst benutzt.

### 4. Druck-Skript anlegen

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdominguez-posh%2FHA-Thermal-Printer%2Fblob%2Fmain%2Fblueprints%2Fscript%2Fha_thermal_printer%2Feinkaufsliste.yaml)

Lege aus dem Blueprint ein Skript an und nenne es „Einkaufsliste drucken“. In den Beispielen unten heißt es `script.einkaufsliste_drucken`.

| Feld | Was hinein gehört |
|---|---|
| Drucker | der Drucker aus Schritt 2 |
| Sensor „Letzter Druck“ | der gleichnamige Sensor des Druckers |
| Einkaufslisten | eine oder mehrere, werden gedruckt und abgehakt |
| To-do-Listen | freiwillig, werden nur gedruckt und nicht abgehakt |
| Schalter für die To-dos | freiwillig, die To-dos kommen nur mit, wenn er an ist |
| Liste für den letzten Zettel | die Liste aus Schritt 3 |
| Meldung ans Handy | zum Beispiel `notify.mobile_app_mein_iphone`, leer = keine Meldung |
| Schriftgröße, Zeilenabstand | 30 und 1,5 sind gut lesbar |

Trag etwas in die Einkaufsliste ein und starte das Skript. Nach etwa 10 bis 20 Sekunden sollte der Zettel kommen.

### 5. Beim Einschalten drucken

1. Öffne die Einstellungen von Bermuda und wähle den Drucker als Gerät aus. Danach gibt es einen `device_tracker`, der beim Einschalten auf „Zuhause“ wechselt.
2. Lege eine Automation an, wechsle in die YAML-Ansicht und füge das ein. Passe die `entity_id` an:

```yaml
alias: Einkaufsliste drucken, wenn der Drucker eingeschaltet wird
triggers:
  - trigger: state
    entity_id: device_tracker.crafts_co_4777_ble_bermuda_tracker
    from: not_home
    to: home
actions:
  - delay:
      seconds: 3
  - action: script.einkaufsliste_drucken
mode: single
```

Nach dem Ausschalten dauert es etwas, bis Home Assistant den Drucker als weg erkennt. Erst danach löst das nächste Einschalten wieder einen Druck aus.

### 6. Knopf „Nochmal drucken“ in der Meldung

Ohne diese Automation kommt die Meldung zwar an, der Knopf darin tut aber nichts:

```yaml
alias: "Einkaufszettel: Knöpfe in der Handy-Meldung"
triggers:
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: EINKAUFSZETTEL_DRUCKEN
    id: EINKAUFSZETTEL_DRUCKEN
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: EINKAUFSZETTEL_NOCHMAL
    id: EINKAUFSZETTEL_NOCHMAL
actions:
  - action: script.einkaufsliste_drucken
    data:
      reprint: "{{ trigger.id == 'EINKAUFSZETTEL_NOCHMAL' }}"
mode: single
```

Auf dem iPhone siehst du den Knopf, wenn du die Meldung gedrückt hältst.

### 7. Knöpfe im Dashboard (freiwillig)

```yaml
type: button
name: Einkaufsliste drucken
icon: mdi:printer-pos
tap_action:
  action: perform-action
  perform_action: script.einkaufsliste_drucken
```

```yaml
type: button
name: Zettel nochmal
icon: mdi:printer-pos-refresh
tap_action:
  action: perform-action
  perform_action: script.einkaufsliste_drucken
  data:
    reprint: true
```

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| Es kommt nichts, auch keine Meldung | Sind alle Listen leer, wird nichts gedruckt. |
| „Einkaufszettel nicht gedruckt“ | Prüfe Papier, Deckel und Akku und drucke nochmal. Es wurde nichts abgehakt. |
| Drucker blinkt rot und reagiert nicht | Schalte ihn aus und wieder ein und prüfe, ob die angepasste Integration installiert ist. |
| Drucker wird nicht gefunden | Schalte ihn ein und schließ die Handy-App. Er schaltet sich nach einiger Zeit selbst aus. |
| Schlechter Empfang | Stell einen ESP32 mit [ESPHome Bluetooth Proxy](https://esphome.io/projects/) in die Nähe. Shelly-Geräte reichen nicht, sie hören nur zu. Der Druck über einen Proxy ist noch nicht getestet. |
| Sehr lange Liste wird nicht gedruckt | Auf einen Zettel passen ungefähr 150 Zeilen. |

## Lizenz

[MIT](LICENSE). Die Drucker-Integration stammt von [cognitivegears](https://github.com/cognitivegears/ha-escpos-thermal-printer) und steht ebenfalls unter MIT.

Dies ist ein privates Projekt ohne Verbindung zu Crafts&Co, Cookidoo oder Home Assistant.
