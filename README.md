# GibbsCAM-Operator-App – Shopfloor Companion für GibbsCAM

Web-App für Bediener an der Maschine: lädt den GibbsCAM-Excel-Report (oder die JSON aus dem
Export-Makro), zeigt je Operation Werkzeug, Bild, Vorschub und Drehzahl mit zwei Schiebern
und speichert geänderte Werte als `<Report>_Op.zip` (Report-Kopie + Begleitdatei für das
Import-Makro).

## Nutzung

Web-App: https://andreasreiss-netizen.github.io/GibbsCAM-Operator-App/
Auf dem iPhone in Safari öffnen → Teilen → „Zum Home-Bildschirm“ – danach läuft sie wie eine App, auch offline.

## Inhalt

| Datei | Zweck |
| --- | --- |
| `index.html` | die komplette App (eine Datei, keine Build-Schritte) |
| `manifest.webmanifest`, `sw.js`, `icons/` | PWA: Installation auf dem Home-Bildschirm, Offline-Betrieb |
| `macros/Ruestplan_Export.mac` | GibbsCAM-Makro: schreibt Teil, Werkzeuge, Operationen als JSON |
| `macros/Ruestplan_Import.mac` | GibbsCAM-Makro: liest `<Report>_Op.txt` und schreibt Drehzahl/Vorschub in die Operationen |

## Ablauf in der Werkstatt

1. In GibbsCAM den Report (Reporter-Plug-in) erzeugen.
2. Report in der App laden, Werte an den Schiebern anpassen, **Speichern**.
3. Zip entpacken, in GibbsCAM `Ruestplan_Import.mac` starten und die `_Op.txt` wählen.

## Hinweise

- Externe Bibliotheken (JSZip, SheetJS) werden von cdnjs geladen und vom Service Worker zwischengespeichert.
- Änderungen an den Schiebern bleiben im Browser des Geräts gespeichert (localStorage), keine Übertragung an einen Server.

## Ruestdatei (Reporter-Bericht, Schema GC-1.x)

Neben dem Standard-Report liest die App den eigenen Reporter-Bericht „Ruestdatei“ (Ruestdatei.txt + Ruestdatei.xlsx im Report-Ordner von GibbsCAM). Sie erkennt ihn automatisch an den Blättern `Kopf` und `Operationen` und liest über die Spaltennamen. Bilder kommen aus `Bilder_Operationen`, `Bilder_Werkzeuge` und `Bilder_Teil` und werden über die Ankerzeile zugeordnet (Spalte A = Op_Nr bzw. T_Nr).

Angezeigt werden zusätzlich Koordinatensystem, Haupt-/Gegenspindel, Ausspannlänge, Schneidenradius bei Drehwerkzeugen, Werkzeug- und Halterbild sowie Geometrie und Fertigteil. Bei konstanter Schnittgeschwindigkeit (CSS) gibt es keine Drehzahl; der Drehzahl-Schieber ist dann gesperrt und vc wird angezeigt. Begleitdatei, Sperrlogik und Import-Makro bleiben unverändert.

## 3D-Ansicht und Makro Ruestplan_Erzeugen.mac

Das Makro `Ruestplan_Erzeugen.mac` erzeugt mit einem Klick den Reporter-Bericht (immer mit Legacy CPR) und je Körper eine STL-Datei (`<Teil>_3D_typ<Typ>_nr<Nr>.stl`) im Ordner der Teiledatei. In der App „Report laden“ wählen und die xlsx zusammen mit allen STL-Dateien markieren. Die App zeigt dann den Knopf „3D-Ansicht“ mit Spannmittel, Rohteil und Fertigteil sowie dem Werkstücknullpunkt. Die Zuordnung Körpertyp → Rolle (0 Fertigteil, 1 Rohteil, 2 Spannmittel) ist vorläufig.
