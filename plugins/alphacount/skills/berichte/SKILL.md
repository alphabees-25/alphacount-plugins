---
name: berichte
description: Auswertungen aus AlphaCount lesen und erklären – BWA, GuV, Bilanz, EÜR, Summen- und Saldenliste, offene Posten; als Datei (PDF, CSV, Excel) exportieren. Für „wie lief das Quartal?“, „zeig mir die BWA“, „GuV 2026 als PDF“.
---

# Berichte

## So geht es richtig

1. Klären, welcher Bericht, welche Firma und welcher Zeitraum gemeint ist. Ohne Angabe: der laufende Monat und das Jahr bis heute.
2. Mit `report.get` den Bericht lesen. Zahlen nur so zitieren, wie die Aktion sie liefert, mit Zeitraum und Stand; keine eigenen Summen, keine Hochrechnung, wenn die Aktion keine liefert.
3. Erklären, was auffällt: größte Posten, Veränderung zum Vorjahr oder Vormonat (dafür `report.get_comparison`), offene Punkte. Bezeichnungen der Positionen stehen wie im Bericht (HGB) – nicht umbenennen.
4. Sind die Zahlen vorläufig (Monat nicht geprüft), das sagen und auf `/alphacount:monatsabschluss` verweisen.
5. Als Datei: mit `report.export` als PDF, CSV oder Excel; den Link aus der Antwort weitergeben.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), dasselbe als Text: den Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob freigegeben werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
