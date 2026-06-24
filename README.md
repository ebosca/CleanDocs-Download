<div align="center">

<img src="https://cleandocs.vercel.app/assets/cleandocs-icon-256.png" width="96" alt="Clean Docs">

# Clean Docs

**Redazione di dati personali (PII), 100% in locale.**
Oscura nomi, email, telefoni, IBAN e altri dati sensibili da PDF, Word, fogli di calcolo e immagini — senza upload, senza cloud, senza riga di comando.

[🌐 Sito ufficiale](https://cleandocs.vercel.app/) · [⬇️ Scarica](https://github.com/ebosca/CleanDocs-Download/releases/latest) · [📋 Tutte le versioni](https://github.com/ebosca/CleanDocs-Download/releases)

</div>

---

## ⬇️ Download

Scarica l'ultima versione dalla pagina **[Releases](https://github.com/ebosca/CleanDocs-Download/releases/latest)**:

| Sistema | File | Note |
|--------|------|------|
| 🍎 **macOS** | `CleanDocs-MacOS.dmg` | Universal (Apple Silicon & Intel) · macOS 12 Monterey o successivo |
| 🪟 **Windows** | `CleanDocs-Windows.exe` | Installer 64-bit · Windows 10 / 11 |

> Gratis, senza account. Scegli il tuo sistema operativo e inizia in meno di un minuto.

## 💾 Installazione

**macOS** — Apri il `.dmg` e trascina **Clean Docs** nella cartella *Applicazioni*.
Al primo avvio: tasto destro → *Apri* (per saltare l'avviso Gatekeeper su app non dello Store).

**Windows** — Avvia l'`.exe` e segui l'installazione guidata in un clic. Nessuna dipendenza esterna.

## ✨ Cosa fa

- **Elaborazione 100% locale** — i documenti non lasciano mai il tuo computer. Nessun upload, nessuna telemetria, funziona offline.
- **8 categorie di dati personali** — nomi, email, telefoni, indirizzi, date, IBAN e numeri di conto, URL personali, segreti e credenziali. Attivi solo ciò che ti serve.
- **Drag & drop in blocco** — trascini decine di file insieme, elaborati in coda con lo stato di ognuno.
- **Oscura anche le immagini** — scansioni e foto vengono analizzate e i dati coperti direttamente nell'immagine.
- **Originali sempre intatti** — vengono salvate copie redatte (`nomefile_redacted.ext`); i file di partenza non vengono mai modificati.
- **macOS e Windows**, con tema chiaro e scuro.

## 📂 Formati supportati

`PDF` · `DOCX` · `TXT` · `CSV` · `PNG` · `JPG`

## 🔒 Privacy

La privacy non è un'opzione, è il punto. Tutto il rilevamento avviene sulla tua macchina: nessun documento viene inviato altrove e non c'è alcun account da creare.

## 🧰 Come funziona

1. **Carica i file** — trascina i documenti o sfoglia le cartelle.
2. **Scegli dove salvare** — la cartella di destinazione per le copie pulite.
3. **Seleziona le categorie** — i tipi di dati da oscurare.
4. **Avvia ed esporta** — il rilevamento gira in locale e salva i documenti redatti.

## ✅ Verifica integrità (SHA-256)

macOS / Linux:

    shasum -a 256 CleanDocs-MacOS.dmg

Windows (PowerShell):

    Get-FileHash .\CleanDocs-Windows.exe -Algorithm SHA256

Confronta l'hash con quello indicato nelle note della release.

---

<div align="center">

© 2026 **Clean Docs** · Creato da Emanuele Riccardo Boscaglia · [cleandocs](https://cleandocs.vercel.app/)

</div>
