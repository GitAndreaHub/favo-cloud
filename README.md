<div align="center">
  <img src="images/favo.png" width="92" height="92" alt="Favo Cloud: sette celle avorio su sfondo giallo">
  <h1>Favo Cloud</h1>
  <p><strong>Il tuo archivio, nel Finder.</strong></p>
  <p>Il cloud di Telegram come un’unità nel Finder del Mac.</p>
  <p><strong>macOS Ventura 13+</strong> · Apple Silicon e Intel · Italiano / English</p>
  <p>
    <a href="https://github.com/GitAndreaHub/favo-cloud/releases/latest/download/FavoCloud.dmg">
      <img src="images/scarica-favo.svg" alt="Scarica Favo Cloud per macOS (DMG)" width="238" height="48">
    </a>
  </p>
</div>

<br>

![Dashboard nativa di Favo Cloud, con trasferimenti e archivio di esempio](images/dashboard.jpg)

## Dal Finder, come una normale cartella

- **Trascina, rinomina e sposta i file.** Le cartelle principali corrispondono ai topic di un unico gruppo privato Telegram.
- **Ritrova le modifiche sugli altri Mac.** Favo sincronizza in automatico. I tempi dipendono dalla rete e dalla dimensione dei file.
- **Tieni d’occhio i trasferimenti.** La barra dei menu mostra lo stato dell’unità senza tenere aperta la finestra principale.
- **Accedi con il tuo account Telegram.** Inserisci API ID e hash della tua app Telegram una sola volta, poi scansiona il QR. Puoi scegliere italiano o inglese prima di accedere.

<p align="center">
  <img src="images/configurazione.jpg" width="57%" alt="Primo accesso di Favo Cloud, con scelta della lingua">
  <img src="images/barra-menu.jpg" width="31%" alt="Controlli rapidi di Favo Cloud nella barra dei menu">
</p>

## Configurazione iniziale

1. Apri [my.telegram.org/apps](https://my.telegram.org/apps) e recupera **App api_id** e **App api_hash** da **API development tools**. Se non hai ancora registrato un’app, creane una lì.
2. Inserisci i due valori in Favo e scegli **Mostra QR**. Dal telefono vai su **Telegram → Impostazioni → Dispositivi → Collega dispositivo**.
3. Una volta collegato l’archivio, puoi montare l’unità e aprirla nel Finder. Non condividere l’hash o il QR.

## Spazio «illimitato», con i limiti di Telegram

Telegram descrive il suo [archivio cloud](https://telegram.org/faq_premium/it) come illimitato. Favo non assegna una quota propria: usa il tuo gruppo privato Telegram per gli allegati e li mostra come file e cartelle nel Finder. Restano i limiti di Telegram per allegati, frequenza dei trasferimenti e account, oltre allo spazio locale eventualmente usato dalla cache. Favo non è un servizio di backup: conserva altrove i file insostituibili.

## Stato del progetto

Le immagini mostrano l’app nativa con dati dimostrativi. Questa versione è sperimentale, è firmata localmente e non è notarizzata da Apple. Richiede macOS Ventura 13 o successivo e Python 3.9+ già presente tramite Xcode, Command Line Tools o la distribuzione Python di python.org.

Favo Cloud è un progetto indipendente, non affiliato a Telegram.

<details>
<summary>English</summary>

**Your archive, in Finder.** Favo Cloud is a macOS app that mounts a private Telegram group as a Finder drive. Browse and move files, follow transfers from the menu bar, and choose English or Italian before signing in. The screenshots use demo data. The universal DMG is experimental and isn’t notarized. First-time setup requires your own Telegram API ID and hash, then QR sign-in.

</details>
