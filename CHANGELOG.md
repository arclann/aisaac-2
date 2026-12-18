# Changelog — AIsaac 2.0

## 2.12.0 — 2026-12-18

### English

**New**
- **Shared items** (Player AI setting, on by default): when any player picks up a collectible from a pedestal or the floor, every player gets the same item too. Active items are only shared if the other player's active slot is free. Can be turned off in the menu and is saved with your settings.

**Fixed**
- **Co-op ghosts:** AI ghosts now fly through walls/obstacles and ignore hazards, and their navigation resets when dying or reviving.
- **Floor revive:** dead players/AI now revive when entering the next floor, even if the floor boss was already killed before they died (the game normally only revives on boss kill).
- **MCM descriptions:** the help text now follows the selected Language immediately instead of staying in one language.
- **Missing accented letters:** MCM/console text no longer loses accented characters (e.g. "Conhecidas úteis" no longer shows as "Conhecidas teis"). UI text is generated in plain ASCII; speech bubbles, captions, stories and rare lines keep their accents.
- **Personas 19–21 in saves:** Spender, Collector and Vengeful now load correctly (previously capped at 18 on load).
- **Older Repentance builds:** the co-op ghost check no longer crashes when the `IsCoopGhost` method isn't available.
- **Kid-speech validation:** the "no mommy clichés" check in the Kid persona now actually tests `mamãe`/`mãe`/`mamá` (its accented words had been corrupted in the build script).
- **Workshop updates:** metadata now carries the page ID (`3857943615`) so the Mod Uploader updates the existing page instead of creating a new one.

### Português (Brasil)

**Novo**
- **Itens compartilhados** (ajuste em Player AI, ligado por padrão): quando qualquer jogador pega um coletável de um pedestal ou do chão, todos recebem o mesmo item também. Itens ativos só são compartilhados se o slot ativo do outro jogador estiver livre. Dá pra desligar no menu e fica salvo nas configurações.

**Corrigido**
- **Fantasminhas do co-op:** a IA fantasma agora atravessa paredes/obstáculos e ignora perigos, e a navegação reinicia ao morrer ou reviver.
- **Reviver ao passar de andar:** jogadores/IAs mortos agora revivem ao entrar no próximo andar, mesmo se o boss do andar já tinha morrido antes deles (o jogo normalmente só revive no kill do boss).
- **Descrições do MCM:** o texto de ajuda agora acompanha na hora o idioma selecionado, em vez de ficar fixo em um idioma.
- **Acentos somindo:** textos do MCM/console não perdem mais letras acentuadas (ex.: "Conhecidas úteis" não vira mais "Conhecidas teis"). Os textos de UI são gerados em ASCII puro; balões de fala, legendas, histórias e falas raras mantêm os acentos.
- **Personas 19–21 no save:** Gastador, Colecionador e Vingativo agora carregam certinho (antes o load limitava a 18).
- **Repentance antigo:** o check de fantasma do co-op não quebra mais quando o método `IsCoopGhost` não existe.
- **Validação das falas da Criança:** o bloqueio de clichês de mãe agora testa `mamãe`/`mãe`/`mamá` de verdade (os acentos estavam corrompidos no script de build).
- **Atualização no Workshop:** o metadata agora tem o ID da página (`3857943615`), então o Mod Uploader atualiza a página existente em vez de criar outra.

## 2.10.0 — 2026-12-17

- Added memory of recent lines (`recent_say`) and automatic repetition repair (`avoid_phrase`) in the Worker/companion; offline speech also avoids repeating recent event lines and persona suffixes.
- Coverage/chaos and quality polish across all 7 languages, plus the Kid persona rewrite (no more "mommy" spam).

## 2.9.1 — 2026-12-17

- Kid persona rewritten in 7 languages; removed repetitive catchphrases and duplicated lines; Worker/companion prompts updated to vary speech.
