---
name: setup
description: Einrichtung einer Firma in AlphaCount fortsetzen – liest, was fehlt (Firmendaten, Steuer, Bank, Belege), stellt die offenen Fragen eine nach der anderen und speichert die Antworten nach Freigabe. Nur auf Aufruf mit /alphacount:setup.
disable-model-invocation: true
---

# Einrichtung fortsetzen

## So geht es richtig

1. `setup.get_status` lesen: was ist erledigt, was offen, was wartet auf eine Person. Die offenen Punkte als kurze Liste zeigen, den ersten vorschlagen.
2. Für Firmendaten und Steuer die Fragen mit `setup.next_questions` holen. Eine Frage auf einmal stellen; Auswahlfragen mit ihren Optionen, nichts erfinden, was die Person nicht gesagt hat.
3. Mehrere Antworten zusammen mit `setup.plan_answers` prüfen lassen und dann mit `legal_entity.update` speichern. Das wartet auf Freigabe – sagen, dass erst gespeichert ist, wenn die Person zustimmt.
4. Bank: Qonto oder Revolut Business über den eigenen Schlüssel der Person (in AlphaCount eintragen, Stand mit `bank_key.get`); sonst ein Konto mit `bank_account.create` und Kontoauszüge als Datei, übernommen mit `transactions.import_rows`. Den Saldo nimmst du nur vom Auszug.
5. Nach jedem Schritt `setup.get_status` neu lesen und den nächsten offenen Punkt nennen. Hört die Person auf, sagen, was noch offen bleibt.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
