---
name: analyze-accounting
description: 'Liest Auswertungen der Bücher und beantwortet Fragen dazu: GuV, Bilanz, BWA, Liquidität, Kennzahlen, Jahresvergleich und Prognose — nur lesend, mit Quelle und Zeitraum. Nutzen, wenn jemand gebuchte Zahlen sehen oder verstehen will („Zeige die GuV“, „Wie ist die Liquidität?“). Planspiele und Was-wäre-wenn: cfo_planning.'
---

# Buchhaltungsdaten auswerten

## Beispiele

- Zeige die GuV
- Wie ist die Liquidität?
- Analysiere meine Buchhaltung
- Erstelle mir ein Controlling-Reporting für 2023–2025
- Reicht das Geld in den nächsten zwölf Monaten?

## So geht es richtig

1. Zeitraum und Rechtseinheit bestimmen.
2. Passende bestätigte Auswertung laden.
3. Quelle und Zeitraum der Antwort nennen.
4. Controlling über Jahre: report.get_comparison (GuV/Bilanz je Jahr) und report.get_metrics (Kennzahlen mit Formel); unvollständige Jahre (completeness) als solche benennen.
5. Ausblick: report.get_forecast — Basis, Worst und Best nennen, die Methode in einem Satz, Warnungen und fällige Steuern zuerst.
6. Zahlen heißen wie auf Dashboard und Finanzen: Umsatz, Kosten, Ergebnis (Umsatz − Kosten; nicht „Gewinn“, nicht „Saldo“), Kassenbestand; Geld auf der Bank: Einzahlungen, Auszahlungen, Zahlungssaldo (Einzahlungen − Auszahlungen, kein Ergebnis). „Saldo“ nur für den Stand eines Kontos. In GuV und Bilanz gelten deren Bezeichnungen (Jahresüberschuss).

## Aktionen

`buchung.list`, `report.get`, `report.get_comparison`, `report.get_dashboard`, `report.get_forecast`, `report.get_metrics`, `transaction.search`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
