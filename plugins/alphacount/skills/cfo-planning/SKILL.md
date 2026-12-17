---
name: cfo-planning
description: 'Rechnet Pläne und Szenarien mit der Prognose-Engine durch und legt sie als Analyse an: Einstellungen, Break-even, Liquiditätsreichweite, Preisänderung, Kredit, SaaS-Kennzahlen, Plan gegen Ist. Nutzen, wenn jemand eine Was-wäre-wenn- oder Planungsfrage stellt („Ab wann sind wir profitabel?“, „Wie lange reicht das Geld im Worst Case?“). Gebuchte Zahlen ablesen: analyze_accounting.'
---

# Planen und rechnen wie ein CFO

## Beispiele

- Wir wollen 2027 drei Entwickler einstellen — wie viel Umsatz brauchen wir ab wann?
- Ab wann sind wir profitabel bei 4 % Wachstum im Monat?
- Wie lange reicht unser Geld im Worst Case?
- Lohnt sich eine Preiserhöhung um 10 %?
- Können wir uns einen Kredit über 100.000 € leisten?
- Wie entwickeln sich MRR, Churn und Net Revenue Retention?

## So geht es richtig

1. Fehlende Annahmen mit Rückfrage an die Person erfragen (Zahl, Datum, Regler) — Bekanntes vorbelegen, höchstens eine Karte.
2. Den Plan als Treiber beschreiben und mit scenario.simulate rechnen; was ein Ziel braucht (Wachstum, Neukunden, Köpfe, Monat), sucht scenario.solve. Keine Zahl selbst schätzen.
3. Ergebnis als Analyse speichern: finance_analysis.create mit passender Vorlage (hiring_plan, break_even, runway) und einer kurzen Erklärung mit Empfehlung; der Canvas öffnet sich.
4. In der Antwort nennen: Break-even, tiefster Kassenbestand (auch Worst Case), nötiger Umsatz, die wichtigsten Annahmen und den Datenstand. Planwerte sind keine Buchungen.
5. Benchmarks (Gehälter, SaaS-Kennzahlen, Zinsen) mit Websuche, nie mit Firmenzahlen in der Suchanfrage; Quellen in sources_json mitgeben.
6. Folgefragen ändern die vorhandene Analyse mit finance_analysis.update (neue Version), statt eine neue anzulegen.
7. Umsatz und Kosten je Produktgruppe (was die Firma kauft und verkauft, „Was kostet uns Cloud/Hosting?“) liest product_group.report auf den Cent; als Analyse mit der Vorlage custom.
8. Die Analyse als Markdown-Link aus `link` nennen; PDF und Excel stehen im ⋯-Menü des Canvas.
9. MRR, ARR, NRR, Churn, Kohorten: report.get_saas_metrics; als Canvas Vorlage saas_metrics. Sagen, woraus gerechnet wurde (bezahlte Umsätze mit Leistungszeitraum) und wie viel ohne bekannten Kunden ist.
10. „Wie liegen wir gegen den Plan?“: finance_analysis.plan_vs_actual. Einen Plan in die offizielle Prognose übernehmen (report.set_forecast_plan) nur auf ausdrücklichen Wunsch — sie gilt für alle in der Firma.
11. Was die Engine nicht rechnet (Kohorten, MRR/Churn aus Kundenumsätzen, Regression, NPV/IRR): finance_dataset.list, dann analysis.run_code; scheitert der Lauf, Code anhand der Fehlermeldung korrigieren. Ergebnis mit runs_json an die Analyse, Bausteine verweisen auf runs.<key>…, dazu {"type":"method","run":"<key>"}. Nie Zahlen aus stdout abschreiben.
12. Gestartet über das „+“ in Finanzen („Neues Szenario“ auf Prognose, „Neue Analyse“ auf Analysen) und noch ohne Frage: mit Rückfrage an die Person (eine Auswahl, Freitext erlaubt) fragen, was durchgerechnet werden soll — Einstellungsplan, Break-even, Liquiditätsreichweite, SaaS-Kennzahlen oder etwas Eigenes; kein Fließtext als Rückfrage. Von der Prognose aus (AKTUELLE ANSICHT „Tab: forecast“) ist das Ergebnis ein Szenario: am Ende mit Rückfrage an die Person fragen, ob es in die Prognose soll — report.set_forecast_plan erst nach dem Ja (sie gilt für alle in der Firma).

## Aktionen

`analysis.run_code`, `finance_analysis.create`, `finance_analysis.get`, `finance_analysis.list`, `finance_analysis.plan_vs_actual`, `finance_analysis.recompute`, `finance_analysis.update`, `finance_dataset.list`, `product_group.report`, `report.get_comparison`, `report.get_forecast`, `report.get_metrics`, `report.get_saas_metrics`, `report.set_forecast_plan`, `scenario.employer_cost`, `scenario.simulate`, `scenario.solve`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
