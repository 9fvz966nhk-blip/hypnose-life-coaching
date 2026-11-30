# Lizenzen, Kosten und Schutz – Website Sibel Keller

Stand: 28.11.2026 · gilt für den Collage-Onepager (`sibel-onepager/`) und das WordPress-Theme (`sibel-wordpress/sibel-collage.zip`).
Hinweis: Das ist eine sorgfältige Prüfung, aber keine Rechtsberatung.

## 1. Alles, was kostenlos und frei nutzbar ist ✅

| Baustein | Wo | Lizenz | Kosten | Pflicht |
|---|---|---|---|---|
| Bootstrap 5.3 | Onepager | MIT | keine | Lizenzhinweis im Code bleibt drin (ist er) |
| Bootstrap Icons 1.13 | Onepager | MIT | keine | Lizenzhinweis im Code bleibt drin (ist er) |
| Schrift **Fraunces** (© 2020 The Fraunces Project Authors) | beide | SIL Open Font License 1.1 | keine | Schrift nicht einzeln verkaufen |
| Schrift **Inter** (© 2016 The Inter Project Authors) | beide | SIL Open Font License 1.1 | keine | dito |
| Schrift **Caveat** (© 2014 The Caveat Project Authors) | beide | SIL Open Font License 1.1 | keine | dito |
| Favicon «SK» (aus Liberation Serif gezeichnet) | beide | SIL Open Font License 1.1 | keine | – |
| **Leaflet 1.9.4** (Kartenprogramm) | beide | BSD-2-Clause | keine | Hinweis «Leaflet» in der Karte (ist drin), Lizenzdatei liegt bei |
| **Kartendaten swisstopo** (Landeskarte) | beide | freie Geodaten des Bundes (OGD), kostenlos, ohne Schlüssel | keine | Quellenangabe «© swisstopo» in der Karte (ist drin) |
| Papierstruktur, gerissene Kanten, Symbole, Farben | beide | selbst erstellt | keine | – |
| WordPress-Funktionen (Blöcke, Menü) | Theme | GPL (Teil von WordPress) | keine | – |
| Links «Route planen» (Google Maps) und «Schweizer Landeskarte» | beide | normale Links, keine eingebettete Google-Karte | keine | – |

**Geändert in dieser Runde:** Die Schriften kamen im Onepager bisher von Google-Servern. Das ist zwar gratis, gilt aber datenschutzrechtlich als heikel (Übermittlung der IP-Adresse an Google; in Deutschland gab es dafür schon Abmahnungen). Die Schriften liegen jetzt in beiden Versionen auf dem eigenen Server. Die Seite lädt beim Öffnen **nichts mehr von fremden Servern**.

## 2. Was Sibel noch bestätigen muss ⚠️

1. **Fotos:** Die Bilder stammen aus ihrem Upload vom 21.11.2026. Mehrere sehen nach gekauften Stockfotos aus (z. B. Mann mit Gedanken-Kritzeleien, Pendeluhr, Mädchen, Zahnräder, Sprung am Strand, Bergsee, Kind im Laub, Frau umarmt sich, Weggabelung, Junge an der Wand). Ich kann die Herkunft nicht prüfen. Bitte klären: Gibt es für jedes Foto eine Lizenz (z. B. Adobe Stock, iStock, Shutterstock, Unsplash, Pixabay) oder ist es ein eigenes Foto? Stockfotos ohne Lizenz können teure Forderungen auslösen (oft mehrere hundert Franken pro Bild). Für den Fall, dass eine Lizenz fehlt, lassen sich die Bilder einfach austauschen (im WordPress-Theme per «Ersetzen»).
2. **Porträt und Praxisfotos:** Wer hat sie gemacht? Bei Fotos eines Fotografen braucht es dessen Erlaubnis für die Website.
3. **Verbandslogos** (Verband Schweizer Hypnosetherapeuten, National Guild of Hypnotists): Mitglieder dürfen sie meist zeigen, die Regeln des Verbands bitte kurz nachlesen.
4. **Referenzen:** Noch Platzhalter. Echte Erfahrungsberichte nur mit Einverständnis der Personen veröffentlichen (Initialen genügen).

## 3. Kann der Code geschützt werden?

Ehrlich gesagt: **technisch nicht vollständig.** Alles, was ein Browser anzeigt (HTML, CSS, JavaScript, Bilder), wird auf den Computer der Besucher geladen und lässt sich dort ansehen und kopieren. Das gilt für jede Website, auch für grosse Firmen. Tricks wie «Rechtsklick sperren» halten niemanden ab, stören aber Besucher und Screenreader. Deshalb habe ich sie bewusst nicht eingebaut.

**Was wirklich schützt, ist das Urheberrecht.** In der Schweiz (URG) sind Texte, Fotos und eine eigenständige Gestaltung automatisch geschützt, ohne Anmeldung. Damit klar ist, wem was gehört, ist jetzt eingebaut:
- ein Urheberrechtshinweis im Code von Onepager und Theme («© 2026 Sibel Keller. Alle Rechte vorbehalten …»),
- der sichtbare «© 2026 Sibel Keller» in der Fusszeile (war schon da),
- im WordPress-Theme eine geteilte Lizenz: Die PHP-Dateien müssen wie WordPress unter GPL stehen, Gestaltung, Skripte, Bilder und Texte sind ausdrücklich «alle Rechte vorbehalten».

Empfehlung zusätzlich: im **Impressum** einen Satz wie «Alle Inhalte dieser Website (Texte, Bilder, Gestaltung) sind urheberrechtlich geschützt. Jede Verwendung ausserhalb dieser Website braucht die schriftliche Zustimmung von Sibel Keller.»

## 4. Karte «So findest du mich»

- Kostenlos und ohne API-Schlüssel: Landeskarte von **swisstopo** (Bund), angezeigt mit Leaflet. Keine Google-Karte, also keine Kosten und kein Google-Konto nötig.
- **Datenschutz:** Die Karte lädt erst, wenn jemand auf «Karte laden» klickt. Wer will, kann «Karten künftig direkt anzeigen» ankreuzen (wird nur im eigenen Browser gemerkt).
- Standort laut amtlichem Adressverzeichnis (geo.admin.ch): Burgstrasse 64c, 8408 Winterthur (47.50664 N, 8.69326 O).

**Textvorschlag für die Datenschutzerklärung:**
> Auf unserer Website kann eine Karte des Bundesamts für Landestopografie swisstopo angezeigt werden. Die Karte wird erst geladen, wenn Sie dies durch einen Klick auf «Karte laden» ausdrücklich wünschen. Dabei wird Ihre IP-Adresse an die Server von swisstopo (Schweiz) übermittelt. Ohne Ihren Klick werden keine Daten übertragen. Schriften werden von unserem eigenen Server geladen; es findet keine Verbindung zu Google statt.

## Formulare und Gruppentermine
Eigener Code (© Sibel Keller), keine fremden Bausteine, keine Kosten. Termine stehen in `src.html` im Block `<script id="termineDaten">` (Anleitung als Kommentar direkt darüber). Versand ohne Server über das E-Mail-Programm; optional Formular-Dienst in `formulare.js` (`FORM_ZIEL`). Details: LIZENZEN-UND-SCHUTZ.md im Projektordner.
