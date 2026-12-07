# Wetter vom Balkon

Ein Bildschirm mit Temperatur und Luftfeuchte. Die Werte kommen nicht aus
diesem Repository: xhip (privat, auf dem Heimrechner) schickt sie alle
15 min an ein ntfy-Thema, die Seite liest die letzte Nachricht. Das Thema
steht nur hinter dem `#` des Links (geht nie an GitHub) und im Browser des
Handys.

## Heizung (`heizung/`)

Sollwerte von drei Räumen, − und + in ganzen Grad. Die Befehle gehen an ein
eigenes ntfy-Thema; xhip holt sie ab, prüft sie und stellt das Thermostat.
Jede Nachricht ist mit einem Schlüssel unterschrieben (HMAC-SHA256), der nur
hinter dem `#` des Links steht und im Browser des Handys bleibt – wer nur
das Thema kennt, kann nichts stellen.
