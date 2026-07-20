# FAQ & Solução de Problemas

Perguntas frequentes e soluções para problemas comuns no WNPCS ModPack.

---

## Perguntas Gerais

**Q: Posso mudar de classe depois de escolher?**
A: Sim. Use o comando `/origin set @s wnpcs:vanguarda` (ou `arcano`/`artifice`) no chat. Requer permissão de operador no servidor. Sua skill tree de Pufferfish Skills resetará, mas seus itens e progressão do mundo permanecem intactos.

**Q: Por que certos itens não posso usar ou equipar?**
A: O PMMO (Project MMO) tem requisitos mínimos de nível para muitos itens. Passe o mouse sobre o item no inventário — um texto vermelho indica o nível e habilidade necessários. Evolua a habilidade correspondente (Mining, Combat, Magic, etc.) para desbloquear.

**Q: Onde encontro receitas de mods específicos?**
A: Pressione `J` para abrir o **JEI (Just Enough Items)**. Você pode pesquisar qualquer item ou bloco, clicar com botão esquerdo para ver receitas de craftagem, ou botão direito para ver como o item é usado em receitas.

**Q: O jogo está muito difícil — os mobs me matam em 2 golpes. É normal?**
A: Sim, o WNPCS tem mobs reforçados pelo PMMO. A dificuldade diminui significativamente após você ter armadura de ferro completa e alguns níveis de Combat. Siga o livro de quests para orientação de progressão — não tente explorar dungeons sem equipamento adequado.

**Q: Posso jogar multiplayer?**
A: Sim! O pack foi desenvolvido pensando em co-op. Veja a seção de servidor abaixo.

**Q: A wiki está desatualizada — onde acho informações mais recentes?**
A: Verifique a página do CurseForge: https://www.curseforge.com/minecraft/modpacks/wnpcs-modpack

---

## Sistema de Habilidades (Pufferfish Skills)

**Q: Minha skill tree não aparece / está vazia.**
A: Certifique-se de que você escolheu uma Classe no menu Origins (`O`). A skill tree só é desbloqueada após a seleção de Origin. Se ainda não aparecer, use `/puffish_skills category unlock @s wnpcs:arcano` (ou `vanguarda`/`artifice`) no console ou com permissão de OP.

**Q: Perdi meus pontos de skill ao trocar de classe — é normal?**
A: Sim. A skill tree é específica de cada classe. Ao trocar com `/origin set`, a árvore reseta. Seus items e experiência de mundo não são afetados.

**Q: Como ganho pontos de skill?**
A: Pontos são obtidos ao subir de nível de XP no Minecraft (kill mobs, minerar, etc.). Verifique o livro de quests pois algumas quests também dão pontos de skill como recompensa.

---

## Performance e Lag

**Q: O jogo trava ao gerar novos chunks — o que faço?**

Tente estas configurações:
1. Reduza **Render Distance** para 6-8 chunks (Opções → Vídeo)
2. Reduza **Simulation Distance** para 6 chunks
3. No Distant Horizons, reduza o LOD para 32 chunks e mude `Distant Generator Mode` para `PRE_EXISTING_ONLY`
4. Feche outros programas pesados enquanto joga

**Q: Quanto de RAM devo alocar ao pack?**

| Situação | RAM Recomendada |
|---------|----------------|
| Solo / Single Player | 6-8 GB |
| Servidor leve (2-4 jogadores) | 10-12 GB |
| Servidor completo (5-8 jogadores) | 14-16 GB |

Para alterar: Abra o CurseForge → Configurações → Minecraft → Alocar Memória.

**Q: Meu FPS está muito baixo mesmo com render distance baixo.**
A: Verifique:
- **Embeddium** (substituto do Sodium para Forge) — deve estar ativo, confira na lista de mods
- Desative **Shaders** se estiver usando — shaders são extremamente pesados com muitos mods
- Reduza **Entity Distance** para 75% nas opções de vídeo
- Certifique-se de estar usando Java 17 64-bit com as flags G1GC

**Flags Java recomendadas (cole no perfil do launcher):**
```
-Xmx8G -Xms4G -XX:+UseG1GC -XX:+ParallelRefProcEnabled 
-XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions 
-XX:+DisableExplicitGC -XX:+AlwaysPreTouch 
-XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 
-XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 
-XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4
```

---

## Sistema de Classes

**Q: Qual classe é a mais fácil para iniciantes?**
A: **Vanguarda** — o foco em combate corpo-a-corpo é mais direto. **Artífice** pode ser complexa inicialmente (requer entender o Create). **Arcano** tem curva de aprendizado alta (muitos sistemas de magia diferentes).

**Q: Posso acessar mods de outra classe?**
A: Sim! O sistema de classes guia a progressão e dá bônus passivos, mas não *bloqueia* outros mods. Um Vanguarda pode usar magia do Ars Nouveau, um Artífice pode usar feitiços. As classes influenciam os atributos e a skill tree, não o acesso aos mods.

**Q: O que acontece se eu não escolher uma classe?**
A: Você não terá atributos passivos nem skill tree, e o livro de quests não irá além do capítulo inicial. É fortemente recomendado escolher uma classe ao entrar.

---

## Mods Específicos

**Q: O Dragon Survival interfere com o sistema de Origins?**
A: Não. São sistemas independentes. Qualquer classe pode se tornar um dragão. A transformação de dragão é uma camada de jogo sobre a classe de Origins — os dois coexistem.

**Q: Como faço para reverter a transformação de Vampiro?**
A: Fale com um Van Helsing NPC ou encontre um Hunter Outpost. Há uma opção de "cura" que reverte a infecção vampírica, mas requer alguns itens específicos (Poção de Cura + materiais de Caçador).

**Q: O Create está mostrando "Incompatible mods" — o que é isso?**
A: Verifique se você está usando Create **0.5.1.j** e não a versão 6.x. O pack vem configurado corretamente, mas se você adicionou mods manualmente, certifique-se de que addons do Create são para a versão 0.5.x e não 6.x.

**Q: O AE2 mostra "Channel capacity exceeded" — o que significa?**
A: Você excedeu o limite de canais do seu cabo ME. Use **ME Dense Cable** (32 canais) no lugar de cabo normal (8 canais) para linhas de alta demanda. Ou instale mais faces do ME Controller.

---

## Servidor Multiplayer

**Q: Como configurar um servidor WNPCS?**

1. Baixe o **Server Pack** do CurseForge (mesma página do modpack, aba "Files")
2. Extraia o arquivo e execute `start.bat` (Windows) ou `start.sh` (Linux/Mac)
3. Configure `server.properties` conforme sua preferência
4. Aloque RAM suficiente (mínimo 8GB)

**Q: Preciso de mod específico no servidor?**
A: A maioria dos mods é necessária tanto no cliente quanto no servidor. Alguns mods são client-only (Distant Horizons, shaders) e não devem estar no servidor.

**Q: Os jogadores podem ter classes diferentes no mesmo servidor?**
A: Sim! Cada jogador escolhe sua própria classe via Origins. Não há restrição de quantos jogadores podem ter a mesma classe.

---

## Problemas Conhecidos e Soluções

| Problema | Causa | Solução |
|---------|-------|---------|
| Crash ao entrar no servidor | Incompatibilidade de mod | Verifique logs em `logs/latest.log` |
| Tela preta ao entrar | Distant Horizons gerando muito | Mude para `PRE_EXISTING_ONLY` |
| Mobs não spawnam | Simulação distance muito baixa | Aumente para 8 chunks |
| Enchanting Table não funciona | Receita desabilitada no pack | Use o Apotheosis Enchanting Setup |
| Skill tree não abre | Origin não selecionada | Pressione `O` e selecione uma classe |
| JEI não mostra receita | Mod não instalado corretamente | Verifique lista de mods no CurseForge |
| Items com afixo sumiram | Chunk não carregado | Recarregue a área |

---

## Links Úteis

- **CurseForge do Pack:** https://www.curseforge.com/minecraft/modpacks/wnpcs-modpack
- **GitHub desta Wiki:** https://github.com/vysdg/wnpcs
- **JEI (Just Enough Items):** Pressione `J` no jogo
- **Lexica Botania:** Craft com Livro + Muda de árvore para guia completo do Botania
- **Engineer's Manual (IE):** Craft com Livro + Alavanca para guia do Immersive Engineering
- **Worn Notebook (Ars Nouveau):** Encontrado em dungeons ou craftado para guia do Ars Nouveau

---

*Fim da wiki — volte ao [início](README.md)*
