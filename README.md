# Greta backt!

Rezeptseite für Greta: Rezepte mit Fotos, Einkaufsliste zum Abhaken und Schritten in einfacher Sprache.

## Funktionen

- Zufallsrezept mit Filter nach Schwierigkeit (einfach, mittel, schwer) und Kategorie
- Rezeptsammlung, sortiert nach Schwierigkeit, aufklappbar
- Anmeldung mit dem Konto von Gretas Update (gleiches Firebase-Projekt, gleicher Klassen-Code)
- Angemeldete Mitglieder: eigene Rezepte eintragen, „Gebacken!“-Kommentare mit Fotos, private Notizen

## Aufbau

- `index.html`: die ganze Seite. Die 15 Grundrezepte stehen direkt im Code.
- `rezepte.json`: alle weiteren Rezepte.
- `img/`: Fotos. Grundrezepte heißen `b0.jpg` bis `b14.jpg`, weitere Rezepte `u-<id>.jpg`.

## Firebase

Daten liegen im Firebase-Projekt `gretas-update` in den Sammlungen `backt_rezepte`, `backt_kommentare`, `backt_fotos` und `backt_privat`. Die nötigen Sicherheitsregeln stehen in `firestore-regeln-greta-backt.txt` und müssen in der Firebase-Konsole eingefügt werden.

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
