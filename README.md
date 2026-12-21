# Greta backt!

Rezeptseite für Greta: Rezepte mit Fotos, Einkaufsliste zum Abhaken und Schritten in einfacher Sprache.

## Funktionen

- Zufallsrezept mit Filter nach Schwierigkeit (einfach, mittel, schwer) und Kategorie
- Rezeptsammlung, sortiert nach Schwierigkeit, aufklappbar
- „Mein Kuchen“: eigene Fotos und Notizen pro Rezept, gespeichert nur im Browser des jeweiligen Geräts

## Aufbau

- `index.html`: die ganze Seite. Die 15 Grundrezepte stehen direkt im Code.
- `rezepte.json`: alle weiteren Rezepte.
- `img/`: Fotos. Grundrezepte heißen `b0.jpg` bis `b14.jpg`, weitere Rezepte `u-<id>.jpg`.

## Neues Rezept eintragen

In `rezepte.json` einen Eintrag ergänzen:

```json
{
 "id": "mein-kuchen",
 "n": "Name des Rezepts",
 "l": "einfach",
 "kat": "Kuchen",
 "m": "Menge · Zeit · Form",
 "z": ["Zutat 1", "Zutat 2"],
 "w": ["Schritt 1", "Schritt 2"],
 "s": "cake",
 "c": "#e0a85a",
 "foto": "img/u-mein-kuchen.jpg",
 "nb": false
}
```

- `l`: einfach, mittel oder schwer
- `kat`: Kuchen, Torten, Blechkuchen, Kekse & Plätzchen, Kleingebäck oder Hefegebäck
- `s`: Zeichnung, falls kein Foto da ist (muffin, loaf, cookie, roll, bundt, sheet, star, cake, braid, puff, swiss, macaron)
- `nb`: `true` zeigt das Schild „Ohne Backen“
