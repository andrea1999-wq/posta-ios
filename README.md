<div align="center">

<img src="docs/icon.svg" width="96" alt="">

# Posta for iPhone and iPad

**Personal email on your own server, on your Home Screen in a minute.**

![iPhone and iPad](https://img.shields.io/badge/iPhone%20%C2%B7%20iPad-iOS%2016.4%2B-000000)
![No App Store](https://img.shields.io/badge/App%20Store-not%20needed-0a64f0)
![English, German, Italian](https://img.shields.io/badge/languages-EN%20%C2%B7%20DE%20%C2%B7%20IT-2e7d32)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-lightgrey)](LICENSE)

**English** · [Italiano](#posta-per-iphone-e-ipad)

<img src="docs/ipad.png" width="840" alt="Posta on an iPad">

<img src="docs/iphone.png" width="240" alt="The inbox on an iPhone"> <img src="docs/iphone-dark.png" width="240" alt="The dark look"> <img src="docs/ipad-dark.png" width="361" alt="An iPad held upright">

<sub>The mail in the pictures is invented; the screens are simulated.</sub>

</div>

> [!NOTE]
> **There is nothing to download here**: on iPhone and iPad, Posta is its web version, made to fit them and added to the Home Screen from Safari. It is not a native app and it is not in the
> App Store. This page explains how to install it and collects the reports about iPhone and iPad; the code is in [posta-webui](https://github.com/andrea1999-wq/posta-webui).

## Install

You need a Posta server ([how to install it](https://github.com/andrea1999-wq/posta-api#installation)) with an HTTPS address and a valid certificate, and iOS or iPadOS 16.4 or newer.

<img src="docs/safari.png" width="240" align="right" alt="In Safari, Posta suggests adding it to the Home Screen">

1. Open the address of your server in **Safari**.
2. Tap **Share**, then **Add to Home Screen**. Posta itself suggests it the first time.
3. Open Posta **from the new icon** and sign in.
4. Turn on notifications in **Settings → Notifications**: in Safari they don't arrive, from the Home Screen they do.

It updates itself together with your server.

<br clear="right">

## What it does

[Everything Posta does](https://github.com/andrea1999-wq/posta-api#everything-it-does), and on these devices:

| | |
|---|---|
| 📱 **Full screen** | without Safari's bars, and nothing hidden behind the camera |
| 🔔 **Notifications** | encrypted; by default they don't say who wrote or what |
| ⌨️ **Writing** | the keyboard doesn't cover "Send", also with the iPhone on its side |
| 🪟 **iPad** | list and message side by side, also held upright |
| 📎 **Attachments** | PDFs, invoices and `.eml` open inside; the iOS sheet saves them or sends them to another app |
| 🔒 **Passkeys** | sign in with Face ID or Touch ID |

## What to know

- Notifications go through Apple's service, as for every web app on iOS: they are encrypted, Apple can't read them.
- There is no lock of its own as in the Android app. On iOS 18 you can lock the icon: hold it down, then "Require Face ID".
- It was tested with Safari's engine and simulated screens, **not yet on a real iPhone or iPad**. If something is off, [open an issue](https://github.com/andrea1999-wq/posta-ios/issues), with the model and the iOS version.

| The family | |
|---|---|
| [posta-api](https://github.com/andrea1999-wq/posta-api) | the server, with the installation guide |
| [posta-webui](https://github.com/andrea1999-wq/posta-webui) | the interface, already included in the server |
| [posta-windows](https://github.com/andrea1999-wq/posta-windows) | the app for Windows and Linux · [download](https://github.com/andrea1999-wq/posta-windows/releases/latest) |
| [posta-android](https://github.com/andrea1999-wq/posta-android) | the app for Android · [download](https://github.com/andrea1999-wq/posta-android/releases/latest) |
| **posta-ios** | the guide for iPhone and iPad (this one) |

## License

AGPL-3.0. Part of [Posta](https://github.com/andrea1999-wq/posta-api), derived from [Ratatoskr](https://github.com/magnuspihl/Ratatoskr).
Found a security problem? [Report it privately](https://github.com/andrea1999-wq/posta-api/security/advisories/new).

---

<div align="center">

<img src="docs/icon.svg" width="96" alt="">

# Posta per iPhone e iPad

**La posta personale sul proprio server, nella schermata Home in un minuto.**

![iPhone and iPad](https://img.shields.io/badge/iPhone%20%C2%B7%20iPad-iOS%2016.4%2B-000000)
![No App Store](https://img.shields.io/badge/App%20Store-not%20needed-0a64f0)
![English, German, Italian](https://img.shields.io/badge/languages-EN%20%C2%B7%20DE%20%C2%B7%20IT-2e7d32)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-lightgrey)](LICENSE)

[English](#posta-for-iphone-and-ipad) · **Italiano**

<img src="docs/ipad.png" width="840" alt="Posta su un iPad">

<img src="docs/iphone.png" width="240" alt="La posta in arrivo su un iPhone"> <img src="docs/iphone-dark.png" width="240" alt="L’aspetto scuro"> <img src="docs/ipad-dark.png" width="361" alt="Un iPad in verticale">

<sub>La posta nelle immagini è inventata; gli schermi sono simulati.</sub>

</div>

> [!NOTE]
> **Qui non c'è niente da scaricare**: su iPhone e iPad Posta è la sua versione web, fatta anche per loro e aggiunta alla schermata Home da Safari. Non è un'app nativa e non sta
> nell'App Store. Questa pagina spiega come si installa e raccoglie le segnalazioni su iPhone e iPad; il codice è in [posta-webui](https://github.com/andrea1999-wq/posta-webui).

## Installazione

Servono un server di Posta ([come si installa](https://github.com/andrea1999-wq/posta-api#installazione)) con un indirizzo HTTPS e un certificato valido, e iOS o iPadOS 16.4 o più recente.

<img src="docs/safari.png" width="240" align="right" alt="In Safari è Posta a suggerire di aggiungerla alla schermata Home">

1. Apri l'indirizzo del tuo server in **Safari**.
2. Tocca **Condividi**, poi **Aggiungi alla schermata Home**. La prima volta lo suggerisce Posta stessa.
3. Apri Posta **dalla nuova icona** ed entra.
4. Accendi le notifiche in **Impostazioni → Notifiche**: dentro Safari non arrivano, dalla schermata Home sì.

Si aggiorna da sola insieme al tuo server.

<br clear="right">

## Che cosa fa

[Tutto quello che fa Posta](https://github.com/andrea1999-wq/posta-api#tutto-quello-che-fa), e su questi dispositivi:

| | |
|---|---|
| 📱 **Tutto schermo** | senza le barre di Safari, e niente nascosto dietro la fotocamera |
| 🔔 **Notifiche** | cifrate; di serie non dicono chi ha scritto né che cosa |
| ⌨️ **Scrivere** | la tastiera non copre «Invia», anche con l'iPhone di lato |
| 🪟 **iPad** | elenco e messaggio affiancati, anche in verticale |
| 📎 **Allegati** | PDF, fatture e `.eml` si aprono dentro; il foglio di iOS li salva o li manda a un'altra app |
| 🔒 **Passkey** | si entra con Face ID o Touch ID |

## Da sapere

- Le notifiche passano dal servizio di Apple, come per ogni app web su iOS: sono cifrate, Apple non le può leggere.
- Non c'è un blocco proprio come nell'app Android. Da iOS 18 si può bloccare l'icona: tienila premuta, poi «Richiedi Face ID».
- È provata con il motore di Safari e schermi simulati, **non ancora su un iPhone o iPad vero**. Se qualcosa non va, [apri una segnalazione](https://github.com/andrea1999-wq/posta-ios/issues) con il modello e la versione di iOS.

| La famiglia | |
|---|---|
| [posta-api](https://github.com/andrea1999-wq/posta-api) | il server, con la guida all'installazione |
| [posta-webui](https://github.com/andrea1999-wq/posta-webui) | l'interfaccia, già compresa nel server |
| [posta-windows](https://github.com/andrea1999-wq/posta-windows) | l'app per Windows e Linux · [scarica](https://github.com/andrea1999-wq/posta-windows/releases/latest) |
| [posta-android](https://github.com/andrea1999-wq/posta-android) | l'app per Android · [scarica](https://github.com/andrea1999-wq/posta-android/releases/latest) |
| **posta-ios** | la guida per iPhone e iPad (questo) |

## Licenza

AGPL-3.0. Fa parte di [Posta](https://github.com/andrea1999-wq/posta-api), derivata da [Ratatoskr](https://github.com/magnuspihl/Ratatoskr).
Un problema di sicurezza? [Segnalazione privata](https://github.com/andrea1999-wq/posta-api/security/advisories/new).
