# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen (Fusha) Erläuterung des Tajwid-Lehrgedichts
*al-Muqaddima al-Jazariyya* von Ibn al-Jazari durch الدكتور أيمن رشدي سويد (Dr. Ayman Suwaid) (81 Vorträge, rund 50 Stunden Audio (vollständig)).
Der Nutzer fragt meist auf Deutsch.

## Wo was steht

- `vortraege/<playlist-nr>-vortrag.md` – ein Vortrag pro Datei; der arabische Titel (Thema, z. B.
  „مخارج الحروف“, „باب المد“, „الوقف والابتداء“) steht in der ersten Zeile und in `INHALT.md`.
- Playlist-Position 80 ist das ganze Gedicht ohne Erklärung, Position 81 ist Folge ٨٠ (Abschluss).
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Für ein Thema zuerst in `INHALT.md` den passenden Vortrag suchen (z. B. „القلقلة“, „الإخفاء“,
  „المد اللازم“, „الضاد والظاء“, „همزة الوصل“).
- Im Text auf Arabisch suchen, ohne Vokalzeichen. Whisper schreibt Hamza und Ta marbuta nicht immer
  einheitlich (أ/ا, ة/ه) – Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate (auch Verse der Jazariyya)
  wörtlich aus dem Transkript übernehmen und übersetzen; Fachbegriffe des Tajwid zusätzlich in
  Umschrift nennen.
- Nenne zu jeder Aussage den Vortrag (Nummer und Titel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler. Vorgemachte
  Aussprachebeispiele sind im Text oft nicht erkennbar – dann auf das Video verweisen.
  Nichts erfinden, was nicht im Transkript steht.
