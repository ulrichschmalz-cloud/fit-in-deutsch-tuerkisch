[README-7.md](https://github.com/user-attachments/files/35854276/README-7.md)
# Fit in… Deutsch – Türkçe konuşanlar için

Selbstlernlehrgang **Deutsch für Lernende mit Türkisch als Herkunftssprache**: 40 Lektionen von null bis zur alltagstauglichen Konversation (Niveau A1–B1).
Dieses Repository enthält die **interaktive Übungs-App**, zu der die QR-Codes im Lehrgangsheft und im Klausurenheft führen.

*Türkçe konuşanlar için Almanca kendi kendine öğrenme kursu: 40 derste sıfırdan günlük konuşma düzeyine (A1–B1). Bu depo, kitaptaki QR kodlarının yönlendirdiği etkileşimli alıştırma uygulamasını içerir.*

**App:** https://ulrichschmalz-cloud.github.io/fit-in-deutsch-tuerkisch/

---

## Bestandteile des Lehrgangs

| Datei | Inhalt |
|---|---|
| `Fit-in-Deutsch-Tuerkisch-Lehrgang.pdf` | 40 Lektionen (135 Seiten). Jede Lektion enthält einen Dialog Deutsch–Türkisch, Wortschatz mit Artikelfarben, Grammatik mit türkischer Erklärung, den Kasten „Türkçe ↔ Deutsch“, Übungen, Aussprache und Kultur mit Video-QR-Code und Kulturaufgabe. |
| `Fit-in-Deutsch-Tuerkisch-Klausuren.pdf` | Übungsklausur (nach L10, A1), Zwischenklausur (nach L20, A1/A2), Abschlussklausur (nach L40, B1) |
| `Fit-in-Deutsch-Tuerkisch-Loesungen.pdf` | Lösungen zu allen Lektionen und Kulturaufgaben, Klausurlösungen, Hörtexte, Musterlösungen, Bewertungsschlüssel |
| dieses Repository | die interaktive App (HTML, keine Installation nötig) |

Die PDFs werden separat ausgegeben und liegen nicht in diesem Repository.

## Die App

Zu jeder Lektion gibt es sieben Übungen:

1. 🎧 **Hören:** den Dialog mit natürlichen Stimmen hören, mit Türkisch-Einblendung und einer Verständnisfrage
2. 🃏 **Wörter:** Karteikarten mit Audio, danach ein Wörter-Quiz
3. ✏️ **Lücken:** Lückensätze mit Prüffunktion
4. 🧩 **Satzbau:** Sätze aus Wortbausteinen bilden (Fokus auf der Verbposition)
5. 🔁 **Übersetzen:** Türkisch → Deutsch schreiben oder sprechen
6. 🎙️ **Sprechen:** Aufnahmefunktion mit automatischer Ausspracherückmeldung
7. 🌍 **Kultur:** Kulturtext (Deutsch/Türkisch), Video-Link, Quiz und Aufgabe

Für die Klausuren gibt es eigene Seiten mit dem Hörtext (Teil 1) und Aufnahmefeldern für das Sprechen (Teil 5).

Zur **Motivation** sammeln Lernende XP-Punkte und Sterne pro Lektion. Es gibt außerdem eine Tage-Serie und Ränge von „Anfänger“ bis „Sprachprofi“.

### Aufnahme und Korrektur

- Lernende hören das Vorbild, nehmen sich mit dem Mikrofon auf und hören die eigene Aufnahme an.
- Die Spracherkennung des Browsers (Chrome, Edge oder Safari) vergleicht das Gesagte mit dem Zielsatz. Sie markiert erkannte und fehlende Wörter und zeigt einen Prozentwert.
- In anderen Browsern bewerten die Lernenden sich selbst.
- Aufnahmen können lokal gespeichert werden (⬇️), z. B. um sie einer Lehrkraft zu schicken.
- **Datenschutz:** Die Aufnahmen bleiben auf dem Gerät. Für die automatische Erkennung schickt der Browser das Gesprochene allerdings an seinen eigenen Spracherkennungsdienst (bei Chrome an Google).

### Stimmen

Alle Hörtexte sind fertig erzeugte MP3-Aufnahmen mit neuronalen deutschen Stimmen (Piper; *Thorsten*, *Kerstin*, *Ramona*, *Karlsson*, Lizenz CC0). Das Sprechtempo passt zum Niveau: A1 langsamer, A2 etwas langsamer, B1 natürlich. In der App lässt es sich zusätzlich auf 0,75× / normal / 1,25× einstellen. Fehlt eine Aufnahme, nutzt die App die beste verfügbare Gerätestimme.

### Fortschritt

Der Lernstand (XP, erledigte Übungen, Notizen zu Kulturaufgaben) wird im `localStorage` des Browsers gespeichert. Er gilt also nur für dieses Gerät und diesen Browser und wird nicht übertragen.

## Direkte Links (QR-Ziele)

| Ziel | URL |
|---|---|
| Startseite | `…/fit-in-deutsch-tuerkisch/` |
| Lektion 1–40 | `…/fit-in-deutsch-tuerkisch/#L01` … `#L40` |
| Übungsklausur | `…/fit-in-deutsch-tuerkisch/#UK` |
| Zwischenklausur | `…/fit-in-deutsch-tuerkisch/#ZK` |
| Abschlussklausur | `…/fit-in-deutsch-tuerkisch/#AK` |

Die Kultur-QR-Codes öffnen jeweils eine YouTube-Suche nach Originalbeiträgen, z. B. von Easy German, DW Deutsch lernen, Tagesschau oder der Sendung mit der Maus.

## Dateistruktur

```
index.html        App (Oberfläche und Logik, eine Datei)
data.js           Inhalte aller 40 Lektionen und 3 Klausuren
audio/L01.js …    Audio je Lektion (MP3 als Data-URI, wird erst beim Öffnen der Lektion geladen)
audio/UK.js, ZK.js, AK.js   Hörtexte der Klausuren
.nojekyll         verhindert Jekyll-Verarbeitung auf GitHub Pages
README.md         diese Datei
```

Insgesamt ca. 21 MB, davon fast alles Audio.

## Veröffentlichen auf GitHub Pages

1. Unter dem Konto `ulrichschmalz-cloud` das Repository **`fit-in-deutsch-tuerkisch`** anlegen (öffentlich).
2. Den Inhalt der ZIP-Datei `fit-in-deutsch-tuerkisch-github.zip` hochladen: *Add file → Upload files*. Wichtig ist, dass `index.html` direkt im Hauptordner liegt und nicht in einem Unterordner.
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **`main`**, Ordner **`/ (root)`** → *Save*.
4. Nach 1–2 Minuten ist die App erreichbar. Mikrofon und Spracherkennung funktionieren dort, weil GitHub Pages über HTTPS ausgeliefert wird.

**Lokal testen:** Im Ordner `python3 -m http.server` starten und `http://localhost:8000` öffnen. Ein Doppelklick auf `index.html` reicht nicht, weil der Browser dann das Mikrofon nicht freigibt.

## Inhalte anpassen

Die Inhalte stehen in `data.js` (`window.COURSE = {lessons: [...], exams: [...]}`). Texte lassen sich dort direkt ändern.

Achtung: Wer den Wortlaut eines Satzes ändert, der eine Aufnahme hat, sollte die Audiodateien neu erzeugen. Bis dahin passt die alte Aufnahme nicht mehr zum geänderten Text.

## Hinweise

- Die Klausuren dienen der Selbsteinschätzung und sind kein offizielles Sprachzertifikat.
- Die Video-Links führen zu Inhalten Dritter auf YouTube. Für deren Inhalt sind die jeweiligen Anbieter verantwortlich.

---

**Urheber:** Ulrich Schmalz
