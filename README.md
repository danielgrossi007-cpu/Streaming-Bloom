<div align="center">
  <img src="assets/logo.png" width="96" alt="Logo di Streaming Bloom">
  <h1>Streaming Bloom</h1>
  <p>Film, serie TV e anime sul tuo desktop.<br>Scopri cosa vedere stasera e cosa uscirà nelle prossime settimane.</p>
  <a href="https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/Streaming-Bloom-Windows-x64.exe"><img src="assets/windows.svg" width="244" alt="Scarica per Windows x64"></a>
  <a href="https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/Streaming-Bloom-Linux-x86_64.run"><img src="assets/linux.svg" width="244" alt="Scarica per Linux x86-64"></a>
  <p><a href="#installazione">Installazione</a> · <a href="https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest">Ultima versione</a> · <a href="https://github.com/danielgrossi007-cpu/Streaming-Bloom/issues/new">Segnala un problema</a></p>
  <img src="assets/home.png" width="100%" alt="La home di Streaming Bloom con il titolo in evidenza e la classifica di oggi">
</div>

## Scegli cosa guardare

| Film e serie TV | Anime |
| :--- | :--- |
| ![Catalogo dei film](assets/film.png) | ![Catalogo anime](assets/anime.png) |
| Filtra per genere, anno, attore o servizio. Il simbolo **4K** identifica i titoli con una fonte UHD. | Scegli la lingua e i sottotitoli tra le opzioni disponibili per ogni episodio. |

### In arrivo

Cerca le prossime uscite per piattaforma nel calendario **Coming Soon**. Apri una scheda per leggere la trama e scoprire il cast.

<img src="assets/piattaforme.png" width="100%" alt="Filtro per piattaforma nel calendario delle uscite">

## Installazione

**Windows 10 e 11 · x64**  
Apri il [file EXE](https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/Streaming-Bloom-Windows-x64.exe). L’installer configura WebView2 e aggiunge i collegamenti al desktop e al menu Start. Servono Internet e .NET Framework 4.8.

**Linux · x86-64**  
Scarica il [file RUN](https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/Streaming-Bloom-Linux-x86_64.run), consenti l’esecuzione nelle proprietà del file e aprilo. In alternativa, dalla cartella del download esegui

```sh
sh Streaming-Bloom-Linux-x86_64.run
```

L’app si avvia e compare nel menu delle applicazioni. Servono un desktop Linux con glibc, le librerie di sistema per Electron, curl, tar e gzip.

Gli installer sono privi di firma digitale. Puoi verificare i file con le [impronte SHA-256](https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/SHA256SUMS).

## Domande frequenti

<details>
<summary><b>Windows segnala “Error opening file for writing” su <code>_ctypes.pyd</code>. Cosa faccio?</b></summary>

Premi **Abort** nel vecchio installer, chiudi Streaming Bloom e scarica di nuovo [l’installer Windows](https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest/download/Streaming-Bloom-Windows-x64.exe). Dalla versione 1.0.1 il setup controlla se il processo del catalogo sta usando i file e lo chiude prima della copia. Puoi reinstallare sopra la versione precedente. Se Windows segnala ancora il file occupato, riavvia il PC e riprova. Evita **Ignore** perché può lasciare incompleta l’installazione.
</details>

<details>
<summary><b>Devo aggiornare il catalogo a mano?</b></summary>

Con una sessione utente attiva e Internet, il processo in background controlla il catalogo ogni 15 minuti anche ad app chiusa. Il calendario viene ricontrollato ogni 12 ore e l’indice degli episodi anime ogni settimana. Le novità possono comparire più tardi se una fonte è temporaneamente irraggiungibile.
</details>

<details>
<summary><b>Come aggiorno l’app?</b></summary>

Chiudi Streaming Bloom e installa la [versione più recente](https://github.com/danielgrossi007-cpu/Streaming-Bloom/releases/latest) per il tuo sistema.
</details>

<details>
<summary><b>Posso vedere tutti i titoli in 4K e HDR?</b></summary>

Qualità video, audio e sottotitoli dipendono dalle fonti disponibili. Per l’HDR servono anche schermo, driver e sistema operativo compatibili.
</details>

---

Usa esclusivamente contenuti a cui hai diritto di accedere.
