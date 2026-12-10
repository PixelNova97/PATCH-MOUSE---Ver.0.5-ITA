[README.md](https://github.com/user-attachments/files/36179967/README.md)
# 🐭 Patch Mouse ITA — Topolino e le sue Avventure

![Versione](https://img.shields.io/badge/versione-0.5-orange)
![Piattaforma](https://img.shields.io/badge/piattaforma-PlayStation%201-blue)
![Lingua](https://img.shields.io/badge/lingua-Italiano-green)
![Stato](https://img.shields.io/badge/stato-completa-brightgreen)

Localizzazione italiana completa di **Topolino e le sue Avventure** (PS1 PAL, **SCES-00248**).

Questa patch parte dalla versione italiana ufficiale del gioco (SCES-00248) con l'obiettivo di **completare la traduzione**: menu, aiuto, storia, selezione livello, menu pausa, crediti e schermate di intermezzo.

> Il file originale non viene mai modificato: la patch crea una copia separata.

## 📸 Screenshot

| | |
|---|---|
| ![Schermata del titolo](screenshots/01_titolo.png) | ![Menu principale](screenshots/02_menu.png) |
| ![Opzioni](screenshots/03_opzioni.png) | ![Copyright](screenshots/04_copyright.png) |
| ![Copione](screenshots/05_copione.png) | ![Gameplay](screenshots/06_gameplay.png) |
| ![Topolino Mania](screenshots/07_topolino_mania.png) | ![Gameplay 2](screenshots/08_gameplay2.png) |

## ✨ Cosa viene tradotto

- Menu principale e opzioni
- Aiuto / istruzioni
- Storia e schermate di intermezzo
- Selezione livello (GURNEY RIDE, MOOSE HUNT, MOOSE CHASE, WILLIE CHASE, SC. FINALE, ecc.)
- Menu pausa e conferma uscita
- Crediti
- Etichette LIVELLO / ESCI / SÌ / NO / DEMO
- Testi e immagini collegate

## 📋 Requisiti

- **Topolino e le sue Avventure** PS1 PAL, versione italiana **SCES-00248**
- Immagine BIN raw **MODE2/2352** da **534.235.632 byte**
- Il programma accetta sia il **BIN** sia il **CUE**

## 🚀 Come si usa

1. Avvia `Patch Mouse ITA.exe`.
2. Premi **SELEZIONA FILE** e scegli il BIN originale o il CUE.
3. Attendi la verifica: se il file è corretto, il pulsante **CONVERTI** si attiva.
4. Premi **CONVERTI** e attendi la fine della conversione.
5. Sul Desktop vengono creati:
   - `<nome>_ITA.bin`
   - `<nome>_ITA.cue` (con tutte le **28 tracce audio**)
   - `Patch_Mouse_IT_log.txt`
6. Carica il file `_ITA.cue` nell'emulatore.

Se esiste già un file `_ITA`, il programma chiede se sovrascriverlo. Il file di partenza viene aperto in sola lettura.

## 🔧 Note tecniche

- La patch lavora **in place**: stessa dimensione del BIN, stessi LBA, nessuna modifica alla struttura del disco.
- Il CUE generato conserva tutte le **28 tracce audio**.
- Il file di partenza non viene mai scritto.


### Checksum

| File | SHA256 |
|---|---|
| `Patch Mouse ITA.exe` | `8F70F75390270890C55A4911DE95549D975F965912325048129F6FBFD29A5220` |
| BIN prodotto `<nome>_ITA.bin` | `3757A4DF3BFBDFD5600857D3B14B8226FA00DCB915E074493AE58DE0BF8A530D` |
| EXE originale `SCES_002.48` | `70D9035CAB6659C62C6D0D5254B5F82F1E6D8DF84BB3AA54C78CBA36BCE1B8F1` |

## 👥 Crediti

Patch italiana realizzata da:

- **Pixel Nova** — traduzione, adattamento, grafica
- **OpenCode** — analisi, programmazione, patch binaria e strumenti

Versione programma: **0.5**

## ⚠️ Disclaimer

Questa è una **traduzione amatoriale non ufficiale**. Non è affiliata a Disney, Activision, Sony o ai rispettivi aventi diritto. Non contiene file del gioco: è necessario possedere una copia originale di *Topolino e le sue Avventure* (SCES-00248).

---

## 🇬🇧 English

Unofficial Italian localization patch for **Mickey's Wild Adventure** (PS1 PAL, **SCES-00248**). It starts from the official Italian release and completes the translation (menus, help, story, level select, pause menu, credits and intermission screens). The original file is never modified: the tool creates a separate `_ITA.bin` + `_ITA.cue`.

**Requirements:** original PAL SCES-00248 BIN (MODE2/2352, 534,235,632 bytes) or its CUE.
**Usage:** run `Patch Mouse ITA.exe` → select the BIN/CUE → Convert → load the generated `_ITA.cue`.
**Credits:** Pixel Nova (translation, adaptation, graphics) and OpenCode (analysis, programming, binary patch, tools). Version 0.5.
