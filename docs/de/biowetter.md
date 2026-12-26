# Biowetter

Der Adapter kann zusätzlich die amtliche Biowetter-Vorhersage des DWD lesen:
`https://opendata.dwd.de/climate_environment/health/alerts/biowetter.json`.
Die Funktion ist standardmäßig aktiv und lässt sich in der Adapterkonfiguration abschalten.
Beim Abschalten werden die Biowetter-Objekte entfernt.

Der DWD liefert elf Zonen A bis K. Diese Zonen sind unabhängig von der Pollenregion.

| Zone | Gebiet |
| --- | --- |
| A | Schleswig-Holstein, Hamburg, nördliches Niedersachsen, Bremen |
| B | Mecklenburg-Vorpommern |
| C | Südwestliches Niedersachsen, Nordrhein-Westfalen |
| D | Östliches und südliches Niedersachsen |
| E | Berlin, Brandenburg und nördliches Sachsen-Anhalt |
| F | Hessen, Rheinland-Pfalz, Saarland |
| G | Südliches Sachsen-Anhalt, Thüringen, Sachsen |
| H | Baden |
| I | Württemberg, Franken ohne östliches Oberfranken |
| J | Niederbayern, Oberpfalz, östliches Oberfranken |
| K | Schwaben, Oberbayern |

Zeiträume: `today_afternoon`, `tomorrow_morning`, `tomorrow_afternoon`, `dayafter_to_morning`, `dayafter_to_afternoon`.

Beispiele:

* `pollenflug.0.biowetter#K.today_afternoon.asthma` enthält den DWD-Text
* `pollenflug.0.biowetter#K.today_afternoon.asthma_index` enthält 0 kein oder positiver Einfluss, 1 gering, 2 mäßig, 3 hoch, -1 unbekannt
* `pollenflug.0.biowetter#K.today_afternoon.recommendation_general` enthält die Empfehlung

![Biowetter-Objekte](../iobroker-pollenflug-biowetter.png)

Zusätzlich gibt es die Web Components `iob-pollenflug-overview` und `iob-biowetter-overview` für AURA, vis, vis-2 und andere Hosts.
Die Biowetter-Übersicht zeigt die sieben Haupteffekte und alle Empfehlungen außer `keine`.
Untereinflüsse bleiben als Datenpunkte erhalten.
AURA kann die Widget-Höhe an den Inhalt anpassen (`size.autoHeight` im Manifest). Die Komponenten nutzen dann ihre natürliche Höhe und blenden die innere Überschrift aus, weil AURA den Widget-Titel selbst zeichnet.
Die Regions- und Zonenlisten sind statische `select`-Felder, weil vis 1.6.2 `selectSendTo` und `autocompleteSendTo` als Textfeld darstellt.
Nach dem Start grenzt der Adapter die Pollen-Regionsliste auf die Regionen ein, die diese Instanz geladen hat.
Lädt der Adapter nur ein Bundesland, erscheint bei einer fehlenden Region oder Zone ein Hinweis.

![vis-2 Übersichtswidgets](../iobroker-pollenflug-vis2.png)

![AURA Übersichtswidgets](../iobroker-pollenflug-aura.png)

Quelle: Deutscher Wetterdienst
