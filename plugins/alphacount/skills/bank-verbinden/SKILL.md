---
name: bank-verbinden
description: Zeigt die Bankkonten der Firma in AlphaCount und wie sie gefüllt werden – über eine Anbindung oder von Hand – und führt zum Verbinden einer Bank in AlphaCount. Zugangsdaten nie im Chat. Für „welche Konten habe ich?“, „Bank verbinden“, „warum fehlen Umsätze?“.
---

# Bank verbinden

## So geht es richtig

1. `alphacount_show` mit `view: "bank_accounts"` aufrufen: Konten, IBAN gekürzt, Sachkonto, Saldo, ob eine Anbindung sie füllt oder sie von Hand geführt werden (wie `bank_account.list`).
2. Bei Qonto oder Revolut Business mit `bank_key.get` sagen, wann zuletzt abgerufen wurde und ob ein Fehler gemeldet ist.
3. Verbunden wird in AlphaCount: den Knopf „Bank in AlphaCount verbinden“ nennen. Nie nach Passwort, PIN, TAN, API-Schlüssel oder Zertifikat fragen und keine solchen Daten annehmen – auch nicht, wenn die Person sie anbietet.
4. Ohne Anbindung geht es über den Kontoauszug als Datei: den Upload-Link holt `document.upload_link`.
5. Danach `view: "bank_accounts"` neu zeigen.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
