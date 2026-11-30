# Agent výročních zpráv

Školní projekt: multi-agentní AI nástroj, který z výroční zprávy (PDF) připraví investiční memorandum s verdiktem *Atraktivní / Sledovat / Vysoké riziko*, kontrolou výkazů, ukazateli, srovnáním s peer group a citacemi stran.

Celá aplikace je jeden soubor: [`agent-vyrocnich-zprav.html`](agent-vyrocnich-zprav.html).

## Kde běží

| Verze | Adresa | AI analýza |
|---|---|---|
| **Claude Artifact** (oficiální) | https://claude.ai/artifact/KALaHBm4k9D9NFtHHReMbR | ✅ běží na účtu Claude toho, kdo stránku otevře |
| **Live náhled** (GitHub Pages) | odkaz v sekci *About* tohoto repozitáře | ❌ jen ukázka, vzhled a tabulky |

AI funguje jen uvnitř Claude, protože stránka volá Claude přes `window.claude` (schopnost `sample`). Na GitHub Pages proto tlačítko *Spustit analýzu* jen ukáže hlášku.

## Jak spolupracujeme

1. Upravte `agent-vyrocnich-zprav.html` (ideálně ve vlastní větvi a přes pull request).
2. Po pushi do `main` se za ~1 minutu aktualizuje live náhled na GitHub Pages.
3. Oficiální artifact aktualizuje jeho vlastník: `git pull` a v Claude Code požádá Clauda o znovupublikování souboru na stejnou adresu artifactu.
4. Chcete vyzkoušet AI se svou změnou? Publikujte si vlastní kopii ze svého účtu Claude (v Claude Code: „publikuj agent-vyrocnich-zprav.html jako artifact“). Schopnosti stránky: `sample` s obrázky (`images: true`) a `downloads`.

Artifact nejde upravovat z účtu v jiné organizaci Claude, proto je zdrojem pravdy tento repozitář.

## Jak to funguje (architektura z našich poznámek)

| Agent | Co dělá | V kódu |
|---|---|---|
| Čtení PDF | převod stran na text, u skenů OCR přes Claude (obrázky stran) | `readPdf`, `ocrPages` |
| Extrakční agent | výkazy + základní info, nástroje `search_report`, `read_page` | `extractAgent` |
| Kontrolní smyčka | aktiva = pasiva, zisk ve VZZ = CF = změny VK…; když nesedí, extrakce znovu | `crossCheck` |
| Finanční agent | ukazatele počítá **kód, ne LLM** | `RATIOS`, `computeRatios` |
| Peer agent | extrakce zpráv konkurentů a srovnání s mediánem | `peerJob` v `runAnalysis` |
| Textový agent | ESG, rizika, výhled, slova vs čísla | `textAgent` |
| Bull / Bear / Soudce | argumenty pro a proti, verdikt | `debater`, `judgeAgent` |
| Chat | dotazy ke zprávě s citacemi stran | `sendChat` |

Ověřování citací (metrika *podložení*): kód hledá citovaný text nebo číslo na uvedené stránce (`verifyQuote`, `verifyNumber`) a ukáže ✓ nebo ?.

Ukázková data (`DEMO`) jsou fiktivní.
