# 🎄 IL MISTERO DI NATALE — Xmas Code Challenge & Live Card Studio

> **Un'avventura interattiva tra codice, sicurezza, cloud e creatività natalizia.**  
> Progetto didattico e di orientamento sviluppato per **ITS Academy ICT Piemonte**.

[![Status](https://img.shields.io/badge/Status-Live-49E2B2?style=for-the-badge)](https://orientamento-its-a-ict-pie.github.io/IL_MISTERO_DI_NATALE/)
[![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-1E7DD3?style=for-the-badge)](#)
[![Tracks](https://img.shields.io/badge/Tracks-Debug%20%7C%20Cyber%20%7C%20Backend%20%7C%20Cloud-E82888?style=for-the-badge)](#)

---

## ✨ Cos'è questo progetto?

**Il Mistero di Natale** è una web app interattiva ambientata in un terminale/IDE dark-mode con nevicata ASCII animata.  
L'utente viene sfidato a dimostrare le proprie abilità informatiche per decifrare un pacco regalo protetto (`payload.dat`) e sbloccare **Xmas Live Card Studio**, un editor visuale e testuale per creare cartoline d'auguri programmabili.

---

## 🚀 Percorsi di Gioco

All'apertura della pagina, ogni giocatore può scegliere il percorso più adatto al proprio livello:

### 🔌 1. *So accenderlo* — Code Debug Mode
Un primo approccio al codice pensato per tutti:
* Ripara **6 variabili mancanti** all'interno di un albero di Natale scritto in sintassi Java (`xmas_tree.java`).
* Consulta il pannello **README integrato** con 6 indizi guidati.
* Compila il codice per illuminare l'albero e sbloccare il premio.

### 🏴‍☠️ 2. *Tropp' Fort'* — Pro Challenge (Noob → Mid → Pro)
Tre percorsi tecnici ispirati ai corsi dell'area ICT, ciascuno composto da **3 sfide a difficoltà crescente**:

| Traccia | Livello 1 (Noob) | Livello 2 (Mid) | Livello 3 (Pro) |
| :--- | :--- | :--- | :--- |
| **🛡️ Cyber Security** | DOM Inspection & Base64 | SQLite Auth Bypass | 16-bit Integer Overflow |
| **⚙️ Backend Dev** | Java Thread-Safety & Atomic | HTTP Rate Limiting | JWT Claims (RFC 7519) |
| **☁️ Cloud & DevOps** | Docker Port Publishing | AWS IAM Least Privilege | Kubernetes Startup Probes |

---

## 🎨 Il Premio: Xmas Live Card Studio

Completando la sfida si accede all'editor **Live Card Studio**, progettato per unire grafica e programmazione front-end:

* **🎛️ Editor Visuale Istantaneo:** Personalizza illustrazioni ASCII, font, pattern di sfondo, colori, dediche e firma.
* **📷 Foto Draggable & Zoomabile:** Carica una foto dal dispositivo, regolane lo zoom e trascinala direttamente dentro la cartolina con mouse o touch.
* **</> Live HTML/CSS Coding:** Modifica il codice sorgente della cartolina in tempo reale, aggiungi animazioni CSS `@keyframes` e usa i token puliti `{{FOTO_UTENTE}}` e `{{QR_CODE}}`.
* **📦 Export Offline-Ready:** Scarica la cartolina in **PNG ad alta risoluzione**, copia il **Data URL** dell'immagine (visualizzabile ovunque anche offline) oppure esporta un file **`.html` autonomo** completo di QR Code per sfidare altri amici.

---

## 🛠️ Architettura & Tecnologie

Il progetto è interamente **statico, client-side e zero-backend**, ospitato su **GitHub Pages**:
* **Core:** HTML5, CSS3 (Grid, Flexbox, CSS Variables, Media Queries app-like per mobile) e Vanilla JavaScript (ES6+).
* **Crittografia / Offuscamento Regalo:** Decifratura client-side tramite `ArrayBuffer` e XOR stream su `payload.dat`.
* **Librerie CDN:**
  * [`html2canvas`](https://html2canvas.hertzen.com/) per il rendering della cartolina in PNG.
  * [`QRCode.js`](https://davidshimjs.github.io/qrcodejs/) per la generazione dinamica del QR Code di sfida.

---

## 📁 Struttura del Repository

```text
├── index.html         # Terminale interattivo con i percorsi Debug, Cyber, Backend e Cloud
├── cartolina.html     # Xmas Live Card Studio (Editor Visuale + Editor Codice + Export)
├── payload.dat        # Asset grafico cifrato sbloccabile al completamento della sfida
├── Comefunziono.md    # Guida dettagliata alle meccaniche e alle funzionalità dell'app
└── README.md          # Panoramica del progetto
