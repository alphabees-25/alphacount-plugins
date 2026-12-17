---
name: bank-buchen
description: Offene Bankumsätze in AlphaCount durchgehen und buchen – je Zeile der Vorschlag von AlphaCount (Konto, Beleg, Sicherheit), gebucht erst nach einem Ja und über die Freigabe; nach einer Korrektur bei einem wiederkehrenden Zahler einmal anbieten, es zu merken. Für „was ist auf dem Konto noch offen?“, „Bankumsätze buchen“, „kategorisiere die Umsätze“.
---

# Bankumsätze buchen

## So geht es richtig

1. Die Firma klären, dann `alphacount_show` mit `view: "bank_feed"` aufrufen (optional `date_from`, `date_to`, `payee` in `arguments`). Die Karte zeigt jede Zeile, die noch keine Buchung hat, mit dem vorgeschlagenen Konto, dem Beleg und wie sicher AlphaCount ist – dieselbe Antwort wie `transaction.search` mit `match_status: "unbooked"`.
2. Ein Vorschlag ist keine Buchung. In diesem Zug nichts buchen. Zusammenfassen, welche Zeilen einen sicheren Vorschlag haben und welche nicht, und fragen, welche gebucht werden sollen.
3. Erst nach einem Ja in einem späteren Zug buchen: mit Beleg und Vorschlag `transaction.accept`, ohne Beleg mit dem bestätigten Konto `transaction.set_account`. Beide ändern die Bücher (R2) und warten auf die Freigabe der Person – im Chat oder in AlphaCount. Eine Zeile ohne Vorschlag nicht raten: fragen, wozu sie gehört, oder den Beleg holen (`document.upload_link`).
4. Korrigiert die Person ein Konto bei einem Zahler, der wiederkommt (mit `transaction.search` und `payee` frühere Zeilen finden), einmal sagen: AlphaCount merkt sich die Korrektur für diese Firma. Ist der Zahler ein Lieferant (`supplier.search`), einmal anbieten, das Konto für den Lieferanten festzulegen (`supplier.reassign_account`) – das bucht auch seine bisherigen Buchungen um; nur nach ausdrücklichem Ja. Nicht bei jeder Zeile erneut fragen.
5. Danach `alphacount_show` mit `view: "bank_feed"` neu aufrufen und sagen, was noch offen ist.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
