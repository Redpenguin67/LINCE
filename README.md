<div align="center">

<img src="assets/logo.png" width="160" alt="LINCE">

# LINCE

![Versione](https://img.shields.io/badge/versione-3.1.11-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--lince__3.1.11__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/rp-lince_3.1.11_all.deb)

</div>

---

## 🎯 A cosa serve

**Localizza Insidie Nascoste in Contenuti Elettronici** — analisi di mail, messaggi, file, immagini, cartelle, link e domini.

## ✨ Che cosa fa

- 🎯 **Campo unico «Bersaglio»:** si scrive, si incolla o si trascina: il tipo si riconosce da solo. Stesso flusso e stessi rapporti per tutto.
- 📎 **File e allegati:** tipo reale dal contenuto, estensioni false o doppie, macro, DDE, modelli remoti, JavaScript nei PDF, script, LNK, ISO, pagine di phishing, archivi (solo elencati) e metadati.
- 🧪 **VirusTotal senza regalare i dati:** prima l'impronta. Un file singolo sconosciuto parte solo se confermi; da cartelle e allegati mai. Limite comune, archivio locale, ripresa dopo l'interruzione.
- 🖼️ **Steganografia e QR:** dati accodati, file poliglotti, blocchi PNG, bit meno significativi, statistiche; codici QR in immagini e PDF, con la destinazione controllata senza aprirla.
- 🔗 **Link e domini:** caratteri che imitano un altro dominio, @ ingannevole, IP, link accorciati, marchi imitati, età del dominio, URLhaus e VirusTotal. Il sito non viene mai contattato.
- ✉️ **Messaggi .eml e indirizzi:** SPF/DKIM/DMARC, spoofing, percorso sul planisfero, link, contenuti nascosti, PEC e mail inoltrate come allegato; per l'indirizzo: SMTP, età del dominio, blacklist, Shodan, data breach con date, dati esposti e password.
- 🔒 **Dati personali protetti:** i destinatari dei messaggi sono mascherati nel log e nei rapporti («m•••o@azienda.it»); all'AI arrivano i risultati con indirizzi, nomi e IP pseudonimizzati.
- 🧠 **Verdetto dai controlli, AI come commento:** Gemini → Groq, se c'è una chiave. L'AI non può abbassare il verdetto: se non è d'accordo, il rapporto lo dice.
- 📄 **Quattro rapporti e Red Penguin OSINT Suite:** PDF per chi decide, HTML tecnico, TXT e JSON, anche dopo uno Stop. Chiavi una volta sola in IGLOO, tema comune.

## Cosa serve

Debian 13 e derivate (LMDE 7, Ubuntu 24.04, Kali) oppure Windows 10/11; Python 3.9+. Nessuna chiave obbligatoria:
i servizi che la chiedono vengono saltati. Le chiavi facoltative (VirusTotal, Shodan, Gemini, Groq…) si inseriscono
in **IGLOO**.

## Esito

| Esito | Quando |
|---|---|
| 🔴 **Pericoloso / Sospetto** | rischio da 5/10 in su |
| 🟡 **Da verificare** | rischio da 2/10 a 4/10 |
| 🟢 **Nessuna anomalia rilevata** | con questi controlli: non vuol dire «sicuro» |

## Installazione

```bash
sudo apt install ./rp-lince_<versione>_all.deb
rp-lince                  # oppure la voce «LINCE» nel menu
```

Il pacchetto è autosufficiente: installa le dipendenze, crea la voce di menu e le cartelle. Per Windows c'è il
setup `LINCE-<versione>-setup.exe`.

## Uso lecito

Contenuti propri, del cliente che ha chiesto l'analisi o messaggi ricevuti dalle caselle che si gestiscono: il
rapporto può contenere dati personali e si condivide solo con chi ne ha titolo.

---
Red-Penguin · Antonio Mazzeo · IamRedPenguin@proton.me · licenza MIT (grafica riservata)

## ⬇️ Scarica

Versione **3.1.11** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-lince_3.1.11_all.deb`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/rp-lince_3.1.11_all.deb) | 📦 Pacchetto per Linux |
| [`LINCE-3.1.11-setup.exe`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/LINCE-3.1.11-setup.exe) | 🪟 Setup per Windows |
| [`LINCE_v3.1.11_Scheda.pdf`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/LINCE_v3.1.11_Scheda.pdf) | 📄 Scheda |
| [`LINCE_v3.1.11_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/LINCE_v3.1.11_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`LINCE_Credits.pdf`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/LINCE_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v3.1.11](https://github.com/Redpenguin67/LINCE/releases/tag/v3.1.11); la versione precedente è fra le [Release](https://github.com/Redpenguin67/LINCE/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-lince_3.1.11_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin OSINT Suite**, o con il comando `rp-lince`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-lince/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`LINCE-3.1.11-setup.exe`](https://github.com/Redpenguin67/LINCE/releases/download/v3.1.11/LINCE-3.1.11-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `LINCE-3.1.11-setup.exe` | `4646b7042b33bcd7f55b8b0d5f2b076dd034776dd63472a753e0ae8936f19b73` | [Referto](https://www.virustotal.com/gui/file/4646b7042b33bcd7f55b8b0d5f2b076dd034776dd63472a753e0ae8936f19b73) |

- **PowerShell:** `Get-FileHash .\LINCE-3.1.11-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
a0a4f44cf5b715f00fe2f5aac06c208adc320daa6ec7fd9c2b44212357113d11  rp-lince_3.1.11_all.deb
4646b7042b33bcd7f55b8b0d5f2b076dd034776dd63472a753e0ae8936f19b73  LINCE-3.1.11-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin OSINT Suite](https://redpenguin67.github.io/suite.html)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
