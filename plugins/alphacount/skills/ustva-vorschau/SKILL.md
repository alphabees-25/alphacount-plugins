---
name: ustva-vorschau
description: Die Umsatzsteuer-Voranmeldung eines Monats oder Quartals aus AlphaCount zeigen – alle Kennzahlen, Zahllast oder Erstattung auf den Cent, Fälligkeit – als Karte im Chat; abgegeben und heruntergeladen wird in AlphaCount. Für „was muss ich für November zahlen?“, „zeig mir die UStVA fürs dritte Quartal“, „Zahllast der Voranmeldung“.
---

# UStVA-Vorschau

## So geht es richtig

1. Firma klären und **nach dem Zeitraum fragen**: Jahr und Monat oder Quartal, je nachdem, wie die Firma abgibt. Nicht selbst einen Zeitraum annehmen. Sagt die Person „aktuell“, den Zeitraum weglassen – dann gilt der, in dem heute liegt.
2. `alphacount_show` mit `view: "ustva"` und `arguments: {"year": …, "period": …}` aufrufen. Die Karte zeigt die Kennzahlen mit ihren Nummern, die Umsatzsteuer, die ELSTER aus Kz 81 und 86 rechnet, und Kz 83 – was zu zahlen oder zu erstatten ist –, dazu die Fälligkeit (mit Dauerfristverlängerung einen Monat später). Dieselben Zahlen liefert `report.ustva`; sie stammen aus derselben Berechnung wie die ELSTER-Datei.
3. Zahlen nur so zitieren, wie sie stehen, auf den Cent. Nichts addieren oder hochrechnen. Fragt die Person, woraus eine Kennzahl besteht, mit `report.ustva_nachweis` und der Kennzahl die Buchungen dahinter zeigen.
4. Was die Karte meldet, beim Namen nennen: keine Buchungen im Zeitraum (fehlen Belege oder Bankumsätze?), Prüfungen mit Differenz, Konten ohne Kennzahl, Hinweise. Für einen Kleinunternehmer ohne § 13b-Umsätze sagt die Karte, dass keine Voranmeldung abzugeben ist – dann nichts weiter vorschlagen.
5. Aus dem Chat wird nichts abgegeben. Die Datei für „Mein ELSTER → Formulardaten hochladen“ und die Übermittlung gibt es in AlphaCount: den Knopf der Karte nennen. Will die Person über AlphaCount senden, erst prüfen (`elster_filing.validate`); die Übermittlung ist ein eigener Schritt, rechtsverbindlich, mit Freigabe in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
