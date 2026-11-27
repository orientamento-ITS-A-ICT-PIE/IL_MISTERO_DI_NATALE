# 🎄 Come Funziona: Xmas Challenge & Live Card Studio

Benvenuto nella guida operativa di **Xmas Challenge**, l'esperienza interattiva firmata **ITS Academy ICT Piemonte** progettata per mettere alla prova logica, spirito d'osservazione e competenze tecniche prima di sbloccare il regalo digitale di Natale.

---

## 🎯 Obiettivo dell'Esperienza

L'applicazione si articola in **due fasi principali**:
1. **La Sfida al Terminale (`index.html`):** Un ambiente IDE simulato in cui l'utente sceglie il proprio livello di difficoltà e risolve enigmi di programmazione, sicurezza, backend o cloud per decifrare il pacco regalo (`payload.dat`).
2. **Il Premio — Xmas Live Card Studio (`cartolina.html`):** Una volta superata la sfida, si sblocca l'accesso all'editor interattivo per creare, personalizzare (anche modificando direttamente il codice HTML/CSS) ed esportare una cartolina natalizia con QR Code integrato.

---

## 🕹️ I Due Percorsi della Sfida (`index.html`)

All'avvio del terminale viene posta una domanda iniziale: *"Quanto sei skillatoh con il PC?!"*. Da qui si diramano due modalità di gioco:

### 🔌 Percorso 1: "So accenderlo" (Modalità Code Debug)
Ideale per chi vuole avvicinarsi al codice in modo intuitivo e guidato.
* **Come funziona:** Viene mostrato un albero di Natale scritto in sintassi Java (`xmas_tree.java`) in cui **6 variabili chiave** sono state rimosse.
* **Supporto:** Nel tab **README (6 Indizi)** sono presenti 6 suggerimenti mirati per dedurre il valore corretto di ogni variabile (numeri, stringhe e booleani).
* **Obiettivo:** Compilare tutti e 6 gli slot e premere **▶ Compila & Run** per accendere le luci dell'albero e decifrare il regalo.

### 🏴‍☠️ Percorso 2: "Tropp' Fort'" (Modalità Pro Challenge — Noob → Mid → Pro)
Pensato per chi ha già dimestichezza con lo sviluppo software e le infrastrutture IT. L'utente può scegliere una tra **tre specializzazioni verticali**, ciascuna strutturata in **3 livelli progressivi** (*Noob*, *Mid*, *Pro*):

1. **🛡️ Cyber Security (`santa_vault`)**
   * **Livello 1 (Noob):** Analisi del DOM tramite gli Strumenti per Sviluppatori del browser e decodifica Base64.
   * **Livello 2 (Mid):** Individuazione di una vulnerabilità di autenticazione su una query SQLite non parametrizzata.
   * **Livello 3 (Pro):** Calcolo di un *Integer Overflow* su tipi numerici a 16 bit con segno in Java (`short`).

2. **⚙️ Backend Dev (`xmas_api`)**
   * **Livello 1 (Noob):** Gestione della concorrenza in Java e prevenzione delle *Race Condition* tramite classi atomiche lock-free.
   * **Livello 2 (Mid):** Standard HTTP e gestione del *Rate Limiting* lato API Gateway.
   * **Livello 3 (Pro):** Struttura dei token JWT (RFC 7519), validazione dei claim standard di scadenza e definizione di claim custom per i permessi.

3. **☁️ Cloud & DevOps (`xmas_cluster`)**
   * **Livello 1 (Noob):** Configurazione del port-mapping nei container Docker (`HOST:CONTAINER`).
   * **Livello 2 (Mid):** Applicazione del principio del *Least Privilege* nelle policy IAM su AWS S3.
   * **Livello 3 (Pro):** Configurazione delle sonde del ciclo di vita dei container in Kubernetes per gestire l'avvio lento dei servizi.

*(Nota: ogni step include un pulsante **💡 Serve un indizio?** attivabile su richiesta senza penalità).*

---

## 🎨 Il Regalo: Xmas Live Card Studio (`cartolina.html`)

Superata qualsiasi sfida, viene decifrato il regalo e sbloccato il **Live Card Studio**, uno strumento completo per realizzare cartoline personalizzate:

* **🎛️ Editor Visuale:** Permette di scegliere illustrazioni ASCII, font tipografici, pattern di sfondo, palette colori, badge, destinatario, firma e messaggio d'auguri.
* **📷 Gestione Foto Interattiva:** È possibile caricare una propria immagine, ingrandirla con lo slider dello zoom, regolare l'altezza del riquadro e trascinarla direttamente con il mouse o con il dito per centrarla.
* **</> Modalità Codice (HTML/CSS):** Per chi vuole il controllo totale, l'editor mostra il sorgente HTML e CSS pulito della cartolina in tempo reale. Si possono aggiungere stili personalizzati, animazioni `@keyframes` e sfruttare i segnaposto `{{FOTO_UTENTE}}` e `{{QR_CODE}}`.
* **📦 Esportazione & Condivisione:**
  * **Scarica / Copia Link:** Genera un'immagine PNG ad alta risoluzione con download diretto e fornisce il Data URL dell'immagine visualizzabile ovunque anche offline.
  * **Esporta .HTML:** Scarica un file HTML autonomo e auto-contenuto pronto da inviare o aprire su qualsiasi dispositivo.
  * **QR Code Integrato:** Ogni cartolina include automaticamente un QR Code che rimanda alla sfida per invitare amici e colleghi a giocare.

---

## 📱 Esperienza Desktop e Mobile

Entrambe le interfacce sono progettate con un layout adattivo:
* Su **Desktop**, l'editor e l'anteprima in tempo reale lavorano affiancati.
* Su **Smartphone**, l'interfaccia assume una struttura statica a schermo pieno (`100dvh`) con una barra di navigazione inferiore rapida per passare istantaneamente tra **Editor**, **Codice** e **Cartolina** senza dispersioni.
