---
name: fsv-erlangen-bruck-flyer-plakat
description: Erstellt Flyer und Plakate für Veranstaltungen und Aktionen des FSV Erlangen-Bruck (Feste, Turniere, Vereinsmeisterschaften, Mitgliedersuche …) im Vereinsstil als A4-Plakat, A5-Flyer (PDF) und Social-Media-Quadrat (PNG). Verwenden, wenn ein Flyer, Plakat, Aushang oder Social-Media-Bild für den Verein gebraucht wird.
---

# FSV Erlangen-Bruck – Flyer und Plakate

Mit diesem Skill entstehen Plakate und Flyer für den **FSV Erlangen-Bruck e.V.** im Stil des Vereins (Website fsverlangenbruck.de, Vereinszeitung, bisherige Vereinsplakate). Wer ihn nutzt, nennt nur die Eckdaten, z. B.:

> Sommerfest, Sa 03.07.2027, ab 14 Uhr, Sportgelände, Grill, Kuchen, Kinderprogramm

**Der Skill legt nur den FSV-Stil fest, keine Themen.** Ob ein Plakat weihnachtlich, sommerlich, faschingshaft oder sportlich wirken soll, ergibt sich aus der Anfrage. Die ausführende KI ergänzt passende Motive selbst (siehe „Anlass und Stimmung“). Ohne solchen Wunsch bleibt das Plakat neutral im Vereinsstil.

Zwei Wege:

- **A – Vorlage rendern (Standard).** Feste HTML-Vorlage füllen und mit dem Skript als PDF/PNG ausgeben. Logo, Schriften und Farben kommen immer aus der Vorlage, Texte werden nicht verfälscht. Immer nehmen, wenn Code ausgeführt werden kann.
- **B – Freies Bildplakat.** Nur wenn ausdrücklich ein Plakat mit Fotos/Bildwelt gewünscht ist oder das Werkzeug keinen Code ausführen kann, aber Bilder erzeugt. Dann gelten die Regeln unter „FSV-Stil“ und „Weg B“.

## FSV-Stil (gilt für beide Wege)

Abgeleitet aus Website, Vereinszeitung und bisherigen Plakaten (z. B. Brucker Cantine Cup, Tennis Herren 30).

**Absender**
- Wappen oben links, gut sichtbar. Immer das Original aus `assets/fsv-wappen.svg` (blauer Schild, schwarz-weißer Rand, Schrift „F.S.V. / ERLANGEN / BRUCK / E.V.“). Nie neu zeichnen, verzerren, umfärben oder beschneiden.
- Schreibweise immer **„FSV Erlangen-Bruck“** mit Bindestrich, auch in Großbuchstaben („FSV ERLANGEN-BRUCK“) und auf Trikots. Nie „FSV Bruck“.
- Abteilung bei Bedarf neben dem Wappen, durch einen schmalen Strich getrennt (z. B. „Tennis“, „Jugendfußball“).

**Farben**
- FSV-Blau `#0073B6`, Navy `#0B3A5B`, Dunkel `#0B2233`, Hellblau `#8EC5EA`, Weiß. Blau und Navy prägen jedes Plakat.
- Text auf Blau oder Navy ist weiß, Text auf Hellblau oder Weiß ist Navy/Dunkel.
- Farben von Partnern (z. B. Rot eines Namenssponsors) nur im Sponsorenlogo oder sparsam beim Sponsornamen; FSV-Blau bleibt die Hauptfarbe. Kein Orange.

**Schrift**
- Kräftig und kompakt: Barlow Condensed (Titel, Datum, Bänder) und Barlow (Text). Titel groß, gern in Großbuchstaben; höchstens zwei Schriften.

**Gestaltungselemente**
- Schräg abgeschnittene Bänder (Vereinszeitung) in Navy, Blau oder Hellblau hinter Überschriften und Kernaussagen. **Keine Pinsel-, Grunge- oder Kreidekanten**: Sie kommen im Vereinsdesign (Website, Vereinszeitung) nicht vor und wirken wie ein beliebiges KI-Plakat.
- Datum groß, mit Kalender-Symbol; Uhrzeit und Ort direkt darunter.
- Informationen als kurze Punkte mit einfachen Linien-Symbolen (weiß auf dunklem, blau auf hellem Grund), in einer Reihe oder Liste – nie als Fließtext.
- Kontakt und Web unten, gern als schmale Navy-Pillen (`tennis@fsverlangenbruck.de`, `fsverlangenbruck.de/…`). Auf Druckplakaten (A4/A5) ein QR-Code zur Web-Adresse; Hashtags wie `#FSVErlangenBruck` nur für Social Media.
- Fotos nur vom Nutzer (Anlage, Vereinsheim, Mannschaft – Personen nur mit deren Einverständnis), mit Navy-Verlauf, damit weißer Text lesbar bleibt.
- Klare Reihenfolge: Wappen/Verein → Titel → Datum, Zeit, Ort → 3–8 Punkte → Kontakt/Web.

**Inhalt**
- **Jede Information genau einmal.** Untertitel wiederholt nicht den Titel, Programm-Zusatz nicht einen Programmpunkt, Laufband nicht die Programmpunkte, Web-Adresse nicht doppelt. Lieber einen Punkt weglassen als doppeln.
- Nichts erfinden: keine Preise, Namen, Uhrzeiten, Gegner, Teilnehmerzahlen oder Programmpunkte, die nicht genannt wurden.
- Personen nie farbig hervorheben.
- Fremde Logos (Sponsoren, Gastvereine) nur als Originaldatei vom Nutzer, nie von einer KI nachzeichnen lassen. Sponsorenlogos werden nicht im Skill abgelegt.

## Anlass und Stimmung

Der Skill gibt **keine** Motive, Farben oder Symbole je Anlass vor. Die ausführende KI entscheidet anhand der Anfrage, ob und wie ein Plakat anlassbezogen wirkt (z. B. weihnachtlich, Fasching, Sommer, Turnieratmosphäre):

- Motive ergänzen das FSV-Design, sie ersetzen es nicht: Wappen, Blau/Navy und Schrift bleiben.
- Akzentfarben nur für Deko, nie für Text.
- Weg A: dafür die Felder `deko` (Symbolname, siehe „Symbole“) und `akzent` (Hexfarbe) setzen. Ohne diese Felder hat das Plakat keine Deko.
- Weg B: Motive in Bildwelt und Hintergrund einbauen.
- Im Zweifel neutral lassen und kurz fragen, ob eine bestimmte Stimmung gewünscht ist.

## Weg A – Vorlage rendern

1. **Eckdaten klären.** Stil: ohne Wunsch immer `website` (siehe „Stile“). Pflicht: Titel, Datum, Uhrzeit, Ort (fehlen Uhrzeit oder Ort, nachfragen; steht beides noch nicht fest, auf Wunsch ohne sie rendern, die Vorlage lässt die Zeilen dann weg). Optional: Zeile über dem Titel (`eyebrow`, z. B. „Tennisabteilung“), Programmpunkte, ein Hinweis (z. B. „Eintritt frei“, „Anmeldung bis …“), ein Sponsor mit Logo. Fehlt eine Pflichtangabe, kurz nachfragen.
2. **Daten-JSON schreiben** (Schema unten; ohne Termin das Layout „Aufruf“). Texte kurz halten: Titel 1–2 Wörter (lange Wörter mit Bindestrich auf zwei Zeilen trennen, z. B. `["Vereinsmeister-", "schaften"]`), Programmpunkte höchstens 4 Wörter, Aufruf-Punkte höchstens 12 Wörter. Vor dem Rendern auf Dopplungen prüfen (siehe „Jede Information genau einmal“). Liefert der Nutzer ein passendes Foto, `foto` setzen.
3. **Dateien des Skills nutzen, nicht nachbauen:** `vorlage/flyer.html` (Layout, Farben, Symbole), `assets/fsv-wappen.svg` (Wappen), `scripts/render.mjs` (Rendern). Nichts davon ändern.
4. **Rendern:** `node <skill-ordner>/scripts/render.mjs daten.json ausgabe` – optional `--stil=vereinszeitung|typo` und `--formate=a4,a5,quadrat` (Standard: Stil aus `stil` im JSON bzw. `website`, alle drei Formate). Ergebnis: `<dateiname>[-stil]-a4.pdf/.png`, `-a5.pdf/.png`, `-quadrat.png`.
   - Fehlt Playwright oder das Paket `qrcode`: `npm i` im Skill-Ordner bzw. `npm i playwright qrcode && npx playwright install chromium` versuchen. Geht `qrcode` nicht zu installieren, entstehen die Plakate ohne QR-Code (im Ergebnis erwähnen).
   - Fehlt Playwright ganz (kein Netz), liefert das Skript nur die HTML-Dateien; diese als Ergebnis geben mit dem Hinweis „im Browser öffnen → Drucken → Als PDF speichern, Ränder: keine, Hintergrundgrafiken an“.
   - **Selbstprüfung:** Die Vorlage prüft jedes Format und meldet Probleme als Warnung (Exit-Code 2): Text abgeschnitten, Text überschneidet Karte/Kachel/Wappen/Fußleiste, große Leerfläche (> 15 % der Höhe), Schrift zu klein (Druck unter 9 pt, Quadrat unter 18 px), Titel/Programm zu lang, Laufband gekürzt, unbekanntes Symbol, Schrift oder Foto nicht geladen. **Nicht mit Warnungen übergeben:** Texte kürzen, Punkte weglassen oder ergänzen und neu rendern, bis das Skript ohne Warnung endet. Lässt sich eine Warnung nicht beheben, sie im Ergebnis nennen.
   - Freie Fläche nutzt die Vorlage selbst: Programmpunkte werden größer (ohne zusätzliche Zeilenumbrüche), bei ungerader Anzahl geht die letzte Kachel über beide Spalten.
5. **Prüfen:** die PNGs ansehen und abhaken: nichts abgeschnitten oder überlappend, nichts doppelt, keine großen Leerflächen, Datum + Wochentag + Uhrzeit + Ort stimmen, Schreibweise „FSV Erlangen-Bruck“, QR-Code zeigt auf die richtige Adresse (steht im Skript-Aufruf nicht, also Feld `qr`/`web` prüfen). Dann alle Dateien als Entwurf zur Freigabe übergeben.

### Stile (`stil`)

| Wert | Aussehen | Wofür |
|---|---|---|
| `website` (Standard) | Navy-Kopf mit Wappen, großer Titel, weiße Terminkarte mit blauem Kalenderblatt, graue Programm-Kacheln, dunkle Fußleiste | Normalfall, passt zur Website |
| `vereinszeitung` | Weiße Seite mit blauen, schräg abgeschnittenen Bändern, großes Wappen vor der Brucker Kirche, Programm mit blauen Kreis-Symbolen; das Band unten zeigt `programm_zusatz` | Aushänge im Stil der Vereinszeitung |
| `typo` | Ganz in FSV-Blau, Titel und Datum (Tag und Monat, ohne Jahr) riesig in Großbuchstaben, schräges Navy-Laufband mit den Programmpunkten (`laufband`), Programm unten im weißen Feld | Plakate, die man von Weitem lesen soll |

### Symbole (`icon`, `deko`)

Programm und Punkte: `getraenke` (Tasse/Heißgetränk), `bier`, `grill`, `essen` (Besteck), `crepes`, `kuchen`, `blasmusik`, `musik`, `tanz`, `feuer`, `gespraech`, `kinder`, `gruppe` (Zuschauer, Mannschaft), `tombola`, `pokal`, `ball`, `tennis`, `maske`, `sonne`, `kalender`, `mail`, `web`, `platz` (Tennis-/Sportplatz), `megafon`, `info`.
Zusätzlich als Deko geeignet: `stern`, `konfetti`, `sonne`, `ball`, `tennis`, `maske`, `feuer`. Ohne `icon` erscheint `info`.

### Daten-Schema

```json
{
  "dateiname": "weihnachtsfeier-2026",
  "stil": "website",
  "eyebrow": "Gemeinsamer Jahresausklang",
  "titel": ["Weihnachts-", "feier"],
  "datum": "2026-12-19",
  "datum_bis": null,
  "zeit": "16:00 – 22:00 Uhr",
  "ort": "Im ehemaligen Birkenwäldchen",
  "karte_zusatz": null,
  "programm_titel": "Programm",
  "programm_zusatz": "in weihnachtlicher Atmosphäre",
  "programm": [
    { "icon": "getraenke", "text": "Glühwein und andere Getränke" },
    { "icon": "grill", "text": "Spezialitäten vom Grill" },
    { "icon": "crepes", "text": "Crêpes" },
    { "icon": "blasmusik", "text": "Posaunenchor Bruck" }
  ],
  "programm_quadrat": null,
  "hinweis": null,
  "laufband": null,
  "deko": null,
  "akzent": null,
  "sponsor": null,
  "foto": null,
  "qr": null,
  "einladung": "lädt ein",
  "web": "fsverlangenbruck.de"
}
```

- `datum` / `datum_bis` im Format JJJJ-MM-TT; Wochentag und Monat berechnet die Vorlage selbst. `datum_bis` für mehrtägige Veranstaltungen.
- `zeit` mit Halbgeviertstrich und Leerzeichen: „16:00 – 22:00 Uhr“ oder „ab 10:00 Uhr“.
- `karte_zusatz`: dritte Zeile in der Terminkarte (z. B. „Eintritt frei“).
- `deko` / `akzent`: nur setzen, wenn eine Stimmung gewünscht ist (siehe „Anlass und Stimmung“). `deko` erscheint als Symbole im Kopf (`website`), neben dem Motto (`vereinszeitung`) bzw. oben rechts und im Laufband (`typo`).
- `sponsor` (optional): `{ "name": "Musterfirma", "text": "Unser Premium-Jugendsponsor", "logo": "sponsor-logo.png" }` – `logo` ist der Pfad zur Logodatei (PNG, JPG, SVG, WebP), relativ zur Daten-Datei; nur die Originaldatei des Sponsors verwenden. Erscheint als weiße Karte oben rechts (`website`, `typo`) bzw. als Zeile über dem Fußband (`vereinszeitung`). Bei `website` entfallen Deko-Symbole, die die Karte berühren.
- Mehrtägig (`datum_bis`): Das Kalenderblatt zeigt z. B. „12–13“ und „Sa – So“.
- `laufband` (nur Stil `typo`): kurze Stichworte, z. B. `["NLZ-Turnier", "U11", "Jahrgang 2016"]`; ohne Angabe die Teile der `eyebrow` (getrennt an „·“), ohne Eyebrow die Programmpunkte. Es erscheinen nur ganze Stichworte; passt nicht alles, entfallen die letzten (Warnung). Zeigt das Laufband die Eyebrow, steht sie nicht noch einmal im weißen Feld. Keine Programmpunkte ins Laufband, die unten schon stehen.
- `foto` (optional): `{ "datei": "anlage.jpg", "position": "center 30%", "ki": false }` oder nur der Dateiname – Foto im Navy-Kopf (`website`, Aufruf), Pfad relativ zur Daten-Datei. Nur Fotos vom Nutzer, keine fremden Bilder aus dem Netz. `"ki": true` druckt den KI-Hinweis (Fußleiste bzw. unter dem Inhalt).
- `qr` (optional): Der QR-Code auf A4/A5 führt standardmäßig zu `kontakt.web` bzw. `web` (ohne `https://` angeben genügt). Eigenes Ziel als Text (`"https://…"`, `"mailto:…"`), `false` schaltet ihn ab. Platz: in der Terminkarte (`website`), unten rechts (`typo`), neben dem Sponsor (`vereinszeitung`, entfällt ohne Platz), im Kopf (Aufruf). Im Quadrat nie.
- A4/A5: höchstens 8 Programmpunkte. Quadrat: höchstens 6 (`programm_quadrat`, sonst die ersten 6 aus `programm`); `hinweis` erscheint nur auf A4/A5.
- A5 ist das A4-Layout verkleinert (Handzettel); A4 für Aushänge; Quadrat (1080 × 1080) für Instagram, Facebook und WhatsApp-Status.

### Layout „Aufruf“ (ohne Termin)

Für Plakate ohne Veranstaltungstermin, z. B. „Mannschaft sucht Verstärkung“, Mitgliedersuche, Trainer gesucht: `"art": "aufruf"` setzen. Dann gibt es kein Datum und kein Programm, sondern Abteilung, Titel, Untertitel, Punkte in ganzen Sätzen, Aufruf, Kontakt-Pillen und Hashtags. Nur im Stil `website`. Formate wie gehabt (A4, A5, Quadrat; im Quadrat entfällt der Untertitel).

```json
{
  "dateiname": "tennis-herren30-2027",
  "art": "aufruf",
  "abteilung": "Tennis",
  "eyebrow": "1. Herren 30 · Landesliga 2",
  "titel": ["Verstärkung", "gesucht!"],
  "untertitel": "Tennis beim FSV Erlangen-Bruck – die erste Herren-30-Mannschaft sucht Verstärkung!",
  "punkte": [
    { "icon": "kalender", "fett": "Sommer 2027:", "text": "Wieder in der Landesliga 2" },
    { "icon": "platz", "text": "Wir spielen auf unserer brandneuen Anlage mit Rebound-Ace-Belägen." }
  ],
  "punkte_quadrat": null,
  "aufruf": "Hast du Bock? Dann melde dich gerne und teile den Post!",
  "kontakt": { "email": "tennis@fsverlangenbruck.de", "web": "fsverlangenbruck.de/abteilung/tennis" },
  "hashtags": ["#FSVErlangenBruck", "#TennisErlangen"],
  "deko": null,
  "akzent": null,
  "sponsor": null,
  "web": "fsverlangenbruck.de/abteilung/tennis"
}
```

- `abteilung` steht groß neben dem Wappen (ohne Angabe „FSV Erlangen-Bruck e.V.“).
- `untertitel` ergänzt den Titel, statt ihn zu wiederholen (also nicht „… sucht Verstärkung!“ unter „Verstärkung gesucht!“).
- `hashtags` erscheinen nur im Quadrat; auf A4/A5 steht stattdessen der QR-Code im Kopf. Die Web-Adresse der Fußleiste entfällt, wenn sie schon als Kontakt-Pille dasteht.
- `punkte`: höchstens 6, je höchstens 2 Zeilen; `fett` (optional) wird vorangestellt. Für das Quadrat bei Bedarf kürzere `punkte_quadrat`.
- `deko` erscheint groß rechts im Kopf (entfällt, wenn ein `sponsor` gesetzt ist).
- `ki_hinweis: true` druckt „Hinweis: KI-generiert, Bild dient nur zur Veranschaulichung.“ (nur nötig, wenn KI-Bilder eingebaut werden).

## Weg B – Freies Bildplakat

Für Werkzeuge mit Bilderzeugung (z. B. ChatGPT), wenn ein Plakat mit Bildwelt gewünscht ist:

- Wappen als Datei (`assets/fsv-wappen.svg` bzw. PNG daraus) mitgeben und unverändert oben links einsetzen; die Bild-KI soll es nicht nachzeichnen. Falls doch: Schild, Schrift und Farben gegen das Original prüfen.
- Aufbau und Farben wie unter „FSV-Stil“: dunkler Navy-/Blau-Grund oder Foto, Überschriften auf schräg abgeschnittenen Bändern (keine Pinselkanten), weiße Großbuchstaben, Infopunkte mit weißen Linien-Symbolen, Kontakt unten.
- Bildwelt: echter Vereinssport und Gemeinschaft passend zur Abteilung (Fußballplatz, Tennisanlage, Halle, Vereinsheim); Trikots in FSV-Blau mit weißer Aufschrift „FSV Erlangen-Bruck“. Stimmung (Abendlicht, Flutlicht, Schnee …) nur nach Anfrage.
- Alle Texte nach dem Erzeugen Buchstabe für Buchstabe prüfen (Bild-KIs verschreiben sich); Fehler korrigieren oder neu erzeugen.
- Bei fotorealistischen KI-Bildern unten klein: „Hinweis: KI-generiert, Bild dient nur zur Veranschaulichung.“
- Keine echten Personen oder fremden Logos erzeugen; diese nur aus vom Nutzer gelieferten Dateien.

## Dateien im Skill

- `vorlage/flyer.html` – die feste Vorlage (Daten, Format und Wappen setzt das Skript ein)
- `assets/fsv-wappen.svg` – Wappen als Vektorgrafik (Blau `#006EB7`, Schwarz, Weiß)
- `assets/bruck-kirche.jpg` – Brucker Kirche (Stil `vereinszeitung`)
- `scripts/render.mjs` – erzeugt HTML, PDF (A4, A5) und PNG (alle Formate) mit Playwright/Chromium, bettet Logos/Fotos ein und erzeugt den QR-Code (Paket `qrcode`)
- `beispiele/weihnachtsfeier-2026.json` – Beispieldaten (Weihnachtsfeier 19.12.2026, ohne Deko)
- `beispiele/cantine-cup-2027.json` – mehrtägiges Turnier mit Deko-Symbol und Programm-Zusatz (ohne Sponsorenlogo; Logos liefert der Nutzer, sie liegen nicht im Skill)
- `beispiele/tennis-herren30-2027.json` – Layout „Aufruf“ ohne Termin (Mannschaft sucht Verstärkung) mit Kontakt-Pillen, Hashtags und QR-Code
