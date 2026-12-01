# شرح متن الجزرية – Dr. Ayman Suwaid – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح متن الجزرية للدكتور أيمن رشدي سويد](https://www.youtube.com/playlist?list=PL5Bb0wPgk9iXZB7xVzzhl7NDAxGnRHu0D)
(Kanal أحمد الشرقاوي – Ahmed Sharkawy): Erläuterung des Tajwid-Lehrgedichts *al-Muqaddima al-Jazariyya*
von Imam Muhammad ibn al-Jazari durch الدكتور أيمن رشدي سويد (Dr. Ayman Rushdi Suwaid), auf Arabisch (Fusha).
Themen: Makharij und Sifat der Buchstaben, Ra und Lam, Nun/Mim sakina, Madd, Waqf und Ibtida',
Maqtu' und Mawsul, Ta'at, Hamzat al-wasl.

- **81 Vorträge, rund 50 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), November 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge (arabische Titel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, `vortraege/<nr>-vortrag.md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Bis Vortrag 79 ist die Playlist-Position gleich der Folgennummer im Videotitel.
Position 80 ist das vollständige Lehrgedicht als Video (ohne Folgennummer), Position 81 ist Folge ٨٠
(die letzte Folge).

## Entstehung

- Audio: yt-dlp 2026.11.23, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
  Die Zeitmarke ist der Start des ersten Segments.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.
- Zeitraum: 29.11.2026

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Verse der Jazariyya und
  Koranbeispiele sind meist richtig erkannt; vorgetragene Aussprachebeispiele (einzelne Laute, Silben)
  gibt Whisper oft nur ungenau oder gar nicht wieder.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
