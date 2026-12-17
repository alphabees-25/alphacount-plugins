---
name: berichte
description: Auswertungen aus AlphaCount zeigen und erklären – GuV, Bilanz, BWA, EÜR, offene Posten, Kapitalfluss (Liquidität) als Karte im Chat, dazu Summen- und Saldenliste und Vergleich; als Datei (PDF, CSV, Excel) exportieren. Für „wie lief das Quartal?“, „zeig mir die BWA“, „GuV 2026 als PDF“.
---

# Berichte

## So geht es richtig

1. Klären, welcher Bericht und welche Firma gemeint ist, und **immer nach dem Zeitraum fragen** (Geschäftsjahr; bei Bilanz und offenen Posten den Stichtag; bei der BWA gern einen Monat). Nicht selbst einen Zeitraum annehmen.
2. GuV, Bilanz, BWA, EÜR, offene Posten und Kapitalfluss mit `alphacount_show` zeigen: `view: "report"`, `arguments: {"report_type": "guv" | "bilanz" | "bwa" | "euer" | "opos" | "cashflow", "year": …}` – bei Bilanz und offenen Posten `stichtag` statt `year`, bei der BWA `month` für eine Monatsspalte. Die Karte liest beim Öffnen und auf „Aktualisieren“ die Zahlen aus `report.get`; sie rechnet nichts.
3. Andere Berichte (Summen- und Saldenliste, Kontenblatt, Anlagen) mit `report.get` lesen. Zahlen nur so zitieren, wie die Aktion sie liefert, mit Zeitraum und Stand; keine eigenen Summen, keine Hochrechnung.
4. Erklären, was auffällt: größte Posten, Veränderung zum Vorjahr oder Vormonat (dafür `report.get_comparison`), offene Punkte. Bezeichnungen der Positionen stehen wie im Bericht (HGB) – nicht umbenennen, nicht übersetzen.
5. Sind die Zahlen vorläufig (Monat nicht geprüft), das sagen und auf `/alphacount:monatsabschluss` verweisen.
6. Als Datei: mit `report.export` als PDF, CSV oder Excel; den Link aus der Antwort weitergeben.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
