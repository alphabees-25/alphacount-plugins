# AlphaCount für Claude

AlphaCount ist eine Buchhaltung für deutsche Unternehmen. Dieses Plugin verbindet Claude mit deinem
AlphaCount-Konto: Claude liest Belege, Kontoauszüge und Rechnungen, schlägt Buchungen vor, schreibt Rechnungen
und Mahnungen, bereitet die Umsatzsteuer-Voranmeldung vor und erstellt Berichte wie BWA, GuV und Bilanz.

## Was das Plugin liest, schreibt und sendet

- **Liest:** die Daten deiner Firmen in AlphaCount, auf die du beim Verbinden Zugriff gibst.
- **Schreibt:** nur über die Aktionen von AlphaCount – Buchungen, Stammdaten und Rechnungen erst nach deiner
  Freigabe. Ohne Freigabe ändert sich nichts an deinen Büchern.
- **Sendet:** Rechnungen und Mahnungen per Mail nur, wenn du es freigibst. An das Finanzamt sendet das Plugin
  nichts; Abgaben laufen in AlphaCount.

Die Verbindung ist der AlphaCount-Connector (`https://mcp.alphacount.ai/mcp`, OAuth). Ohne Konto legst du beim
Verbinden eins an; der Start-Tarif kostet nichts.

Installieren in Claude Code:

    /plugin marketplace add alphabees-25/alphacount-plugins
    /plugin install alphacount@alphacount-plugins

In Claude Desktop und Cowork: in den Plugin-Einstellungen den Marktplatz `alphabees-25/alphacount-plugins` hinzufügen und
AlphaCount installieren.

Version 0.1.11. Datenschutz: https://alphacount.ai/datenschutz · AGB: https://alphacount.ai/agb ·
Hilfe: https://alphacount.ai/kontakt
