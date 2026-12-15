# Rune Cooldown HUD (Fabric 1.18.2, ComplexMC Factions)

Mod **solo client**. Mostra un pannello verticale con le abilita' delle rune che hai davvero:

```
Swift Strike (55s)    (arancione)
Sneeze ready          (verde)
```

## Come funziona

1. **Quali abilita' hai**: ogni secondo la mod legge la descrizione degli item nel tuo inventario
   (armatura, offhand, hotbar e zaino) e cerca i nomi delle abilita' (es. "Swift Strike I" sui gambali).
   Le abilita' degli item che non hai non compaiono.
2. **Cooldown sempre visibile**: quando il sistema `/binds` e' aperto, il server mostra le boss bar con il tempo
   (es. `Swift Strike (55s)`). La mod legge quel tempo e poi **lo conta da sola**, anche a binds chiusi.
   Parte anche appena usi un'abilita': legge il messaggio in chat "You used your ..." e usa il cooldown
   della guida per quel livello.
3. Una boss bar **senza tempo** nel titolo vuol dire abilita' pronta.
4. Quando il cooldown finisce: **"<Nome> ready"** (verde).

Il database interno (`abilities.json`, 137 abilita' di Factions) viene dalla
[guida ufficiale](https://www.mc-complex.com/forums/vanilla/wiki-page/80/complex-runes-guide-infuser-tomes-and-every-rune-2026/).

## Novita' v1.4.0

- **Warm-up armature**: quando indossi un pezzo di armatura con rune, il pannello mostra `Nome warming up (7.5s)` finche' non puoi usarla
  (letto dal messaggio "Your Helmet's Seasonal Rune is warming up ... (7.5s)").
- **Solo abilita' nei binds**: il pannello mostra solo le abilita' che sono nel tuo `/binds`. La mod le impara da sola quando apri `/binds`
  (le salva in `boundAbilities` nella config). Se un'abilita' non e' nei binds non compare nessuna riga.
  Interruttore **Only bound** nelle impostazioni (config: `onlyBound`).
- **Cooldown subito dopo l'uso**: oltre al messaggio in chat, la mod legge anche i messaggi della action bar/di sistema (`ClientPlayNetworkHandlerMixin`)
  e riconosce il **tasto premuto mentre `/binds` e' aperto** (config: `detectHotkeys`). Il cooldown viene dal database, non serve riaprire `/binds`.
- **"ready" col colore dell'abilita'** (prima era sempre verde).
- **Impostazioni**: trasparenza dello sfondo (slider 0-100%), bordo ON/OFF e colore del bordo (hex RRGGBB). Dimensione massima **200%**.
- Tutti i testi di debug e i log sono in inglese.

## Colori

Ogni abilita' in cooldown ha il **colore della sua crate** (es. High on Love = rosa, tema San Valentino).
I colori sono nel campo `color` di `abilities.json` e sono una mia assegnazione per tema:
si possono cambiare dalla config con `colorOverrides`, ad esempio:

```json
"colorOverrides": { "High on Love": "FF69B4", "Swift Strike": "00FFAA" }
```

## Impostazioni in gioco

Premi **K** (si cambia da Opzioni > Comandi > Rune Cooldown):

- **Trascina** il pannello per spostarlo
- **Rotella** o pulsanti **- / +** per ingrandire e rimpicciolire: il pannello cresce/si riduce **dal centro** in tutte le direzioni
- Il menu e' in inglese. Interruttori: **Only my items**, **Item type check**, **Debug**, **Auto-discover**, **Hide boss bars** (nasconde le boss bar vanilla)

## Come ottenere il .jar

1. Carica su GitHub tutti i file di questa cartella **trascinando le cartelle intere** (`src`, `gradle`, `.github`...).
2. Scheda **Actions**: parte da solo il workflow `build`.
3. A build verde scarica l'artifact `runecooldown-jar`: dentro c'e' `runecooldown-1.4.0.jar`.

Per aggiornare una versione gia' caricata basta trascinare di nuovo le cartelle e i file sul repository:
quelli con lo stesso percorso vengono sostituiti.

## Installazione su Lunar Client

1. Launcher Lunar > versione **1.18.2** con modulo **Fabric**.
2. Trascina nella finestra del launcher `runecooldown-1.4.0.jar` e **Fabric API 0.77.0+1.18.2**.
3. Se Lunar crasha con la mod, prova Fabric normale con gli stessi due file.

## Se il pannello e' vuoto o sbagliato

Lascia `debug` attivo (default). In chat compaiono righe come:

- `[RuneCD] abilities found in items: Swift Strike 1` — cosa ha riconosciuto negli item.
  Se dice "none" ma hai item con abilita', prova a disattivare **Item type check**.
- `[RuneCD] unrecognized boss bar: "..."` — titoli che non corrispondono a nessuna abilita'.

Nel file `logs/latest.log` (cartella di gioco) le righe `[RuneCD] item ...` contengono la descrizione completa
degli item: servono per correggere il riconoscimento se il formato e' diverso dal previsto.

## Config (`config/runecooldown.json`)

| Opzione | Cosa fa |
| --- | --- |
| `useAbilityColors` | colore della crate per le abilita' in cooldown (se `false` usa `colorCooldown`) |
| `readyUsesAbilityColor` | anche "ready" nel colore dell'abilita' invece che verde |
| `colorOverrides` | colori personalizzati per abilita', es. `{"High on Love": "FF69B4"}` |
| `onlyOwned` | mostra solo abilita' degli item che hai (o in cooldown) |
| `strictItemType` | l'abilita' conta solo se scritta sul tipo di item giusto |
| `onlyBound` | mostra solo le abilita' che sono nei tuoi binds |
| `detectHotkeys` | avvia il cooldown quando premi il tasto di un bind con `/binds` aperto |
| `warmupFormat`, `warmupSeconds` | testo e durata del warm-up delle armature |
| `bgTransparency` | trasparenza dello sfondo in % (0 = pieno, 100 = invisibile) |
| `showBorder`, `colorBorder` | bordo on/off e colore |
| `scanScope` | `inventory` (tutto), `hotbar` (armatura + hotbar), `equipped` (armatura + item in mano) |
| `tiers` | livello forzato, es. `{"Flurry": 3}` |
| `readyFormat`, `cooldownFormat` | testi, con `{name}` e `{time}` |
| `minutesFrom` | da quanti secondi usare m:ss (0 = sempre secondi) |
| `timeRegex` | come leggere i secondi dal titolo delle boss bar |
| `x`, `y`, `width`, `rowHeight`, `scale`, `maxRows` | posizione e dimensioni (`scale` massimo 2.0 = 200%) |
| `colorBackground`, `colorBorder`, `colorReady`, `colorCooldown` | colori AARRGGBB (`colorCooldown` e' il colore di riserva) |

## Limiti attuali

- Il collegamento diretto a `/binds` non c'e': la mod non puo' leggere i bind dal server, ricava tutto da boss bar, chat, action bar, tasti e item.
- Per sapere quali abilita' sono nei binds devi aprire `/binds` almeno una volta (poi la lista viene ricordata).
- Il cooldown a binds chiusi parte dal messaggio in chat o dall'ultima volta che hai visto la boss bar:
  se usi un'abilita' senza che compaia il messaggio, il pannello la mostra pronta finche' non riapri `/binds`.
- Abilita' non presenti nella guida (es. quelle del kit vKit non elencate) non sono nel database.
- Zaino, reliquia e set completo sono item personalizzati: per questi il controllo del tipo item e' disattivato.
