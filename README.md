# AlphaCount plugins for Claude

Bookkeeping for German companies in Claude: receipts, bank, invoices, VAT and annual returns.

This repository is the marketplace Claude installs the AlphaCount plugin from. It is **generated** from the
AlphaCount repository — do not edit it by hand and do not open pull requests here; changes made here are
overwritten.

> **Pre-release test build (0.1.0).** Not listed in the Claude directory yet. Some actions the skills name
> (the free "Start" plan, statement import, Qonto and Revolut) are not live on the AlphaCount server yet.

## Install

Claude Code:

    /plugin marketplace add alphabees-25/alphacount-plugins
    /plugin install alphacount@alphacount-plugins

Claude Desktop and Cowork: add the marketplace `alphabees-25/alphacount-plugins` in the plugin settings and
install **AlphaCount**. Then connect your AlphaCount account when Claude asks.
