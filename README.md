# 🧾 OCR per PDF Scannerizzati

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tesseract.js](https://img.shields.io/badge/Tesseract.js-3D8FC6?style=for-the-badge)
![PDF.js](https://img.shields.io/badge/PDF.js-F40F02?style=for-the-badge)

Un'applicazione web avanzata per l'estrazione di testo da PDF scannerizzati tramite tecnologia OCR (Optical Character Recognition) e la rinomina automatica dei file basata sui dati estratti.

## ✨ Funzionalità

- 🖱️ **Drag & Drop** dei file PDF
- 🔍 **Riconoscimento OCR** multilingua
- 📋 **Estrazione automatica** di numeri di avviso ed esercizio
- ✏️ **Modifica manuale** dei dati estratti
- 💾 **Download singolo** o in archivio ZIP
- 🎯 **Interfaccia intuitiva** con feedback visivo
- ⚡ **Elaborazione in background** senza server esterni

## 🚀 Come utilizzare l'applicazione

### 1. 📥 Caricamento file

![Caricamento](https://img.shields.io/badge/Passaggio-1-blueviolet)

- Trascina i file PDF nell'area designata **oppure**
- Clicca su "Seleziona PDF" per scegliere i file dal dispositivo

> **Nota**: L'applicazione supporta il caricamento multiplo di file.

### 2. ⚙️ Configurazione OCR

![Configurazione](https://img.shields.io/badge/Passaggio-2-blueviolet)

- Seleziona la **lingua** del testo presente nei documenti
- Imposta il **timeout** per l'elaborazione (consigliato 2 minuti)
- Clicca su **"Avvia Processo OCR"** per iniziare l'elaborazione

### 3. 🔍 Estrazione dati

![Estrazione](https://img.shields.io/badge/Passaggio-3-blueviolet)

- Il sistema elaborerà ogni pagina dei PDF con tecnologia OCR
- I progressi saranno visibili attraverso la barra di avanzamento
- I numeri di avviso ed esercizio verranno estratti automaticamente

### 4. ✏️ Verifica e modifica (opzionale)

![Modifica](https://img.shields.io/badge/Passaggio-4-blueviolet)

- Verifica i dati estratti in ogni card del documento
- Se necessario, clicca su **"Modifica"** per correggere manualmente i valori
- Conferma le modifiche con **"Salva"**

### 5. 💾 Download dei file

![Download](https://img.shields.io/badge/Passaggio-5-blueviolet)

- Scarica i file singolarmente con il pulsante **"Scarica"** in ogni card
- Oppure scarica tutti i file in un archivio ZIP con **"Scarica Tutti"**

## 🌐 Lingue supportate

L'applicazione supporta il riconoscimento OCR nelle seguenti lingue:

| Lingua | Codice | Stato |
|--------|--------|-------|
| Italiano | `ita` | ✅ Supportato |
| Inglese | `eng` | ✅ Supportato |
| Francese | `fra` | ✅ Supportato |
| Tedesco | `deu` | ✅ Supportato |
| Spagnolo | `spa` | ✅ Supportato |
| Portoghese | `por` | ✅ Supportato |
| Olandese | `nld` | ✅ Supportato |

## 🛠️ Tecnologie utilizzate

- **Tesseract.js** - Motore OCR per l'estrazione del testo dalle immagini
- **PDF.js** - Libreria per l'estrazione di pagine dai documenti PDF
- **JSZip** - Creazione di archivi ZIP per il download multiplo
- **FileSaver.js** - Gestione del download dei file sul dispositivo client
- **Download.js** - Supporto aggiuntivo per il download dei file

## 📁 Struttura del progetto
