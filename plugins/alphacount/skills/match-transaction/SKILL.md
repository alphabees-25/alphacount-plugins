---
name: match-transaction
description: 'Findet zu einem Bankumsatz den passenden Beleg und gleicht ihn ab; gibt es keinen Beleg, setzt es das Konto direkt oder bucht mit „Beleg folgt“. Nutzen, wenn es um eine einzelne Zahlung geht („Finde die Rechnung zu dieser Transaktion“). Alle offenen Umsätze auf einmal: routine_bank_reconcile.'
---

# Transaktion abgleichen

## Beispiele

- Finde die Rechnung zu dieser Transaktion
- Gleiche die Zahlung ab

## So geht es richtig

1. Transaktion und vorhandene Kandidaten laden.
2. Den Transaktionsmatching-Graphen starten — nur, wenn es einen Beleg zu finden gibt.
3. Match erst nach Ergebnisprüfung akzeptieren.
4. Sagt die Nutzerin, es gibt keine Rechnung oder der Kontoauszug reicht, oder findet document.search keine: kein Graph, sondern das Konto direkt setzen (transaction.set_account). Kommt die Rechnung noch: transaction.book_without_receipt mit dem Konto und einer Notiz, welcher Beleg folgt.
5. Weiß die Nutzerin nicht, wofür die Zahlung war, und gibt es keinen Beleg: kein Konto raten und keine Privatentnahme als Ausweg anbieten, nur damit die Zahlung „erledigt“ ist — sie bleibt offen. Sag, wie sich der Zweck klären lässt (Empfänger fragen, Mail, Vertrag). Eine Entnahme bucht nur, wer sagt, dass die Zahlung privat war; bei einer Personengesellschaft (GbR, OHG, KG) auch, welcher Gesellschafter.

## Aktionen

`document.search`, `transaction.accept`, `transaction.book_without_receipt`, `transaction.get`, `transaction.match`, `transaction.run_matching_workflow`, `transaction.set_account`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
