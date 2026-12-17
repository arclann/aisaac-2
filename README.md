# AIsaac 2.0 + AIsaac Brain companion

**AIsaac 2.0** is a standalone fork of the original **AIsaac** mod for The Binding of Isaac: Rebirth, with an optional **LLM Brain** that gives the AI a personality and a voice.

All credit for the original AIsaac and its AI goes to **Nato Potato**. Check out the original mod on Steam Workshop:
https://steamcommunity.com/sharedfiles/filedetails/?id=1639509771

---

## Downloads

| File | What is it? |
|---|---|
| **[AIsaacBrain_companion.zip](https://github.com/arclann/aisaac-2/releases/latest/download/AIsaacBrain_companion.zip)** | Companion app for Windows (optional) — needed only for the LLM Brain mode. Comes with a ready-to-use `config.json` and `INICIAR.bat`. |
| **[AIsaacBrain.exe](https://github.com/arclann/aisaac-2/releases/latest/download/AIsaacBrain.exe)** | The companion executable alone, if you prefer to set up your own config. |
| **[aisaac_2_mod.zip](https://github.com/arclann/aisaac-2/releases/latest/download/aisaac_2_mod.zip)** | The full AIsaac 2.0 mod, if you don't use the Steam Workshop. |
| [AIsaac2_preview_1024.png](https://github.com/arclann/aisaac-2/releases/latest/download/AIsaac2_preview_1024.png) | Cover art (1024×1024). |
| [AIsaac2_preview_512.jpg](https://github.com/arclann/aisaac-2/releases/latest/download/AIsaac2_preview_512.jpg) | Cover art (512×512, same as `previewpic.jpg`). |

The mod is **completely playable offline** — the companion is only needed for the LLM Brain.

---

## English — how to use

### 1. Install the mod
- **Steam Workshop:** subscribe to AIsaac 2.0 and enable it in the game's Mods menu. If the original AIsaac is also enabled, turn one of them off — they can't run together.
- **Manual:** download `aisaac_2_mod.zip`, extract the `aisaac_2` folder into
  `...\Steam\steamapps\common\The Binding of Isaac Rebirth\mods\`
  and enable **AIsaac 2.0** in the Mods menu.

### 2. Set it up in game
Open **Mod Config Menu → Player AI**:
- **Player1 AI:** On
- **LLM Brain:** On
- **LLM persona:** pick one of the 20 personas, or **Roulette** to roll a random persona each run
- **Language:** English / Português (Brasil) / Español / Français / Deutsch / Italiano / Polski
- **Speech display:** Both / Caption only / Bubble only
- **Speech opacity:** 100% down to 40%

Play a run. The AI plays for you, explores, dodges, shoots, picks up items and talks. Without the companion it uses the built-in offline AI and offline speech lines (including little stories about Isaac's past).

### 3. Optional: turn on the LLM Brain
1. Download **AIsaacBrain_companion.zip** and extract it to a folder like `C:\AIsaacBrain`.
2. Double-click **INICIAR.bat** (or run `AIsaacBrain.exe run --config config.json` in a terminal) and leave the window open while playing.
3. That's it — the `config.json` inside the zip already points to the AIsaac Brain Worker. No API key is stored in the companion.
4. If your game or mod folder is somewhere non-standard and the companion can't find it, set `mod_dir` and `log_path` in `config.json` (or run `AIsaacBrain.exe init --force --worker-url ... --token ... --mod-dir ... --log-path ...`). The Worker URL and token are inside `config.json`.
5. Without the companion (or if the internet/Worker quota runs out), the mod simply falls back to offline mode.

### Troubleshooting
- **Windows warns about the .exe:** it isn't code-signed, so SmartScreen may say "Windows protected your PC". Click **More info → Run anyway**.
- **Where's the log?** `%APPDATA%\AIsaacBrain\companion.log`
- **Test the brain without launching the game:** `AIsaacBrain.exe test --config config.json --persona crianca`
- **Steam Workshop mod folder:** if you subscribed to the mod on the Workshop, `mod_dir` is inside `...\steamapps\workshop\content\250900\<MOD_ID>`.

---

## Português (Brasil) — como usar

### 1. Instale o mod
- **Steam Workshop:** inscreva-se no AIsaac 2.0 e ative no menu de Mods do jogo. Se o AIsaac original também estiver ativo, deixe só um ligado — os dois não podem rodar juntos.
- **Manual:** baixe `aisaac_2_mod.zip`, extraia a pasta `aisaac_2` para
  `...\Steam\steamapps\common\The Binding of Isaac Rebirth\mods\`
  e ative o **AIsaac 2.0** no menu de Mods.

### 2. Configure no jogo
Abra o **Mod Config Menu → Player AI**:
- **Player1 AI:** On
- **LLM Brain:** On
- **LLM persona:** escolha uma das 20 personas, ou **Roleta** para sortear uma por run
- **Language:** English / Português (Brasil) / Español / Français / Deutsch / Italiano / Polski
- **Speech display:** Both / Caption only / Bubble only
- **Speech opacity:** 100% até 40%

Jogue normalmente. A IA controla o personagem, explora, desvia, atira, pega itens e fala. Sem o companion ela usa a IA offline e as falas offline já embutidas no mod (incluindo historinhas sobre o passado do Isaac).

### 3. Opcional: ligar o LLM Brain
1. Baixe o **AIsaacBrain_companion.zip** e extraia para uma pasta fixa, por exemplo `C:\AIsaacBrain`.
2. Dê dois cliques em **INICIAR.bat** (ou rode `AIsaacBrain.exe run --config config.json` num terminal) e deixe a janela aberta enquanto joga.
3. Pronto — o `config.json` que vem no zip já aponta para o Worker do AIsaac Brain. Nenhuma chave de API fica dentro do companion.
4. Se o jogo ou o mod estiverem em outro caminho e o companion não encontrar sozinho, ajuste `mod_dir` e `log_path` no `config.json` (ou rode `AIsaacBrain.exe init --force --worker-url ... --token ... --mod-dir ... --log-path ...`). A URL e o token estão dentro do `config.json`.
5. Se o companion não estiver aberto (ou a internet/cota do Worker acabar), o mod volta sozinho para o modo offline.

### Problemas comuns
- **O Windows avisa sobre o .exe:** ele não é assinado, então o SmartScreen pode mostrar "O Windows protegeu seu PC". Clique em **Mais informações → Executar assim mesmo**.
- **Onde fica o log?** `%APPDATA%\AIsaacBrain\companion.log`
- **Testar o cérebro sem abrir o jogo:** `AIsaacBrain.exe test --config config.json --persona crianca`
- **Pasta do mod no Steam Workshop:** se você assinou o mod pelo Workshop, o `mod_dir` fica em `...\steamapps\workshop\content\250900\<ID_DO_MOD>`.

---

## Personas (20 + Roulette)

Balanced / Equilibrado · Coward / Covarde · Greedy / Ganancioso · Fanatic / Fanático · Joker / Piadista · Brawler / Brigão · Lucky / Sortudo · Rusher / Apressado · Explorer / Explorador · Cheapskate / Mão de Vaca · Saint / Santinho · Trickster / Trapaceiro · Philosopher / Filósofo · Tryhard · Kid / Criança · Paranoid / Paranoico · Proud / Orgulhoso · Spender / Gastador · Collector / Colecionador · Vengeful / Vingativo · **Roulette / Roleta** (random persona each run).

## Credits

- Original **AIsaac**: Nato Potato — https://steamcommunity.com/sharedfiles/filedetails/?id=1639509771
- **AIsaac 2.0** fork, LLM Brain, companion, speech and translations: Arclan.
- Built for The Binding of Isaac: Rebirth. Thanks to Edmund McMillen and Nicalis for the game.
