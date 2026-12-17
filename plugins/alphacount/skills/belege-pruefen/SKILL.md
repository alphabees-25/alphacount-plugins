---
name: belege-pruefen
description: Belege durchsehen, deren Buchungsvorschlag in AlphaCount auf eine Person wartet – was gelesen wurde, welches Konto vorgeschlagen ist, wie sicher AlphaCount ist, und der Weg zur Freigabe. Für „welche Belege muss ich prüfen?“, „zeig mir den Telekom-Beleg“, „stimmt das Konto?“.
---

# Belege prüfen

## So geht es richtig

1. `alphacount_show` mit `view: "receipts"` aufrufen: die Belege, deren Vorschlag wartet – Datei, Lieferant, Betrag, vorgeschlagenes Konto, Sicherheit (wie `buchung.list_pending_reviews`).
2. Für einen Beleg `alphacount_show` mit `view: "receipt"` und `arguments: {"document_id": …}`: die gelesenen Felder (Lieferant, Nummer, Datum, Netto, USt, Brutto), das vorgeschlagene Konto und der Knopf, der den Beleg in AlphaCount öffnet (wie `document.get`).
3. Die Beträge so zitieren, wie sie gelesen wurden. Weicht etwas vom Papier ab, die Person fragen, nicht selbst rechnen.
4. Stimmt der Vorschlag, nach einem Ja `document.accept_classification`; ist das Konto falsch, mit dem Konto der Person `document.correct_classification`. Beide ändern die Bücher (R2) und warten auf die Freigabe.
5. Danach `view: "receipts"` neu zeigen und sagen, was noch wartet.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
