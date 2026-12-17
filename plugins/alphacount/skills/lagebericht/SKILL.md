---
name: lagebericht
description: Kurzer Lagebericht der Firma aus AlphaCount – Umsatz, Kosten, Kassenbestand je Geldkonto, geschätzte Steuern, wartende Belege, dazu Kennzahlen über die Jahre und was als Nächstes zu tun ist. Für „wie steht die Firma?“, „Lagebericht“, „wie lief das Quartal?“.
---

# Lagebericht

## So geht es richtig

1. Den Zeitraum klären (Standard: die letzten 30 Tage, für ein Quartal `from_date` und `to_date`).
2. `alphacount_show` mit `view: "health"` aufrufen: Umsatz, Kosten, Kassenbestand je Geldkonto, geschätzte Steuern und die Belege, die warten (wie `report.get_dashboard`).
3. Für das Ergebnis eines Zeitraums `report.get` mit `report_type: "finance_overview"`; für die Entwicklung über Jahre `report.get_metrics`. Die Begriffe so nennen, wie AlphaCount sie nennt: Umsatz, Kosten, Ergebnis (Umsatz − Kosten), Kassenbestand.
4. Den Bericht in drei Teilen schreiben: was gut läuft, was auffällt, was als Nächstes zu tun ist – höchstens drei Punkte, jeder mit der Zahl aus einer Aktion. Keine Prognose ohne `report.get_forecast`.
5. Steht die Abstimmung der Bank aus oder warten Belege, das als ersten nächsten Schritt nennen (Skills `abstimmen`, `belege-pruefen`).

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
