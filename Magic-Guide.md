# Guia de Magia

Progressão completa de todos os mods de magia no WNPCS. Este guia é principalmente para a classe **Arcano**, mas qualquer classe pode acessar esses sistemas.

---

## Ars Nouveau

**Conceito:** Sistema de conjuração customizável onde você cria seus próprios feitiços combinando Glyphs.

### Começando
1. Encontre ou crafte um **Worn Notebook** — aparece em baús de masmorra, bibliotecas de aldeias e estruturas do Ars Nouveau (Arcanist Tower)
2. Leia o notebook com atenção — ele explica cada sistema no jogo
3. Encontre uma **Archwood Tree** (árvores coloridas personalizadas que nascem em biomas do Ars) e colete troncos de Archwood e Mana Blooms

### Infraestrutura Principal
Construa nesta ordem:

| Estrutura | Como Construir | Propósito |
|-----------|---------------|---------|
| **Source Jar** | Shard de Ametista + Jarra | Armazena Source (energia mágica) |
| **Agronomic Sourcelink** | Coloque perto de plantações | Gera Source com crescimento de plantas |
| **Imbuement Chamber** | Blocos de Deepslate + Source Gem | Crafta Source Gems e imbui itens |
| **Enchanting Apparatus** | Arcane Pedestal + núcleo de Enchanting | Estação de craftagem principal |
| **Bookwyrm Lectern** | Livingwood + Bookwyrm | Gera Source automaticamente próximo |

### Tiers do Livro de Feitiços

| Tier | Nome | Requisito de Desbloqueio |
|------|------|--------------------------|
| 1 | Novice Spellbook | Crafte com Archwood + Source Gem |
| 2 | Apprentice Spellbook | Mate um boss do Ars Nouveau (Wilden Trinity) |
| 3 | Archmage Spellbook | Complete ritual específico de Archmage |

### Sistema de Glyphs

Cada feitiço é construído com três categorias de Glyphs:

- **Glyphs de Forma** — como o feitiço viaja: `Projectile`, `Burst`, `Touch`, `Self`, `Orbit`, `Underfoot`, `Wall`, `Bolt`
- **Glyphs de Efeito** — o que o feitiço faz: `Fire`, `Freeze`, `Heal`, `Lightning Bolt`, `Summon Vex`, `Break`, `AOE`
- **Glyphs de Modificador** — amplifica ou altera: `Amplify`, `Extend Time`, `Delay`, `Fortune`, `Bounce`, `Pierce`

**Exemplos de feitiços:**
- `Projectile + Fire` — bola de fogo
- `Projectile + Freeze + Amplify` — fragmento de gelo poderoso que lentifica
- `Self + Heal + Extend Time` — auto-cura prolongada
- `Burst + Lightning Bolt + AOE` — tempestade de raios em área

### Familiares (Starbuncles, Whirlisprig, Drygmy)

Ars Nouveau adiciona criaturas familiares que trabalham para você:

| Familiar | Como Invocar | Função |
|---------|-------------|--------|
| **Starbuncle** | Starbuncle Charm | Transporta itens automaticamente entre inventários |
| **Whirlisprig** | Whirlisprig Charm | Planta e colhe plantações automaticamente |
| **Drygmy** | Drygmy Charm | Gera drops de mob passivamente próximo |
| **Golem de Ametista** | Golem Charm | Minera clusters de Ametista |

### Integração com Ars Creo
Com **Ars Creo** (incluído), Starbuncles podem alimentar maquinário do Create. Uma Starbuncle Wheel colocada em uma fonte de rotação usa energia de Starbuncle para gerar força rotacional do Create — conectando magia e tecnologia.

---

## Iron's Spellbooks

**Conceito:** Magia acadêmica com grimórios (livros de feitiços) de poder crescente e pergaminhos de feitiço encontrados no mundo.

### Escolas de Feitiços

| Escola | Cor | Especialização |
|--------|-----|---------------|
| Fogo | Vermelho | Dano de queimadura, AoE de fogo |
| Gelo | Azul | Lentidão, congelamento, dano frio |
| Sagrado | Amarelo/Branco | Cura, dano contra mortos-vivos, luz |
| Evocação | Roxo | Telequinese, força, invocações |
| Eldritch | Roxo escuro | Dobra da realidade, vazio, instabilidade |
| Sangue | Carmesim | Lifesteal, projéteis de sangue, hemorragia |
| Natureza | Verde | Veneno, enraizamento, terra |
| Relâmpago | Amarelo | Raio em cadeia, paralisia |

### Progressão de Grimório

Grimórios determinam quantos slots de feitiço você tem e o nível máximo de feitiço que pode conjurar:

```
Grimório de Cobre (2 slots, nível 1-2)
  → Grimório de Ferro (3 slots, nível 1-3)
  → Grimório de Ouro (4 slots, nível 1-4)
  → Grimório de Diamante (5 slots, nível 1-5)
  → Grimório de Netherite (6 slots, nível 1-5, durabilidade bônus)
```

Atualize um grimório combinando-o com o próximo tier de lingote + grimório existente em uma mesa de ferraria.

### Encontrando Feitiços
Feitiços são adquiridos como **Pergaminhos de Feitiço** de:
- Baús de masmorra (comum)
- Estruturas de Torre de Mago (tier médio)
- Trocas com mobs Apothecarist, Cultist e Cryomancer
- Drops de boss (alto tier)

Para aprender um feitiço: segure o Pergaminho e clique direito → abre menu para atribuir a um slot do grimório.

### Mobs Principais para Drops de Feitiço

| Mob | Onde Encontrar | Drops Notáveis |
|-----|--------------|----------------|
| Apothecarist | Aldeias e estruturas | Arcane Essence, pergaminhos de baixo nível |
| Cultist | Masmorras e ruínas | Pergaminhos de nível médio |
| Archevoker | Variantes de Woodland Mansion | Arcane Essence (em quantidade) |
| Cryomancer | Estruturas em biomas frios | Pergaminhos da escola Gelo |
| Necromancer | Estruturas de cemitério | Pergaminhos de Sangue/Eldritch |
| Dead King | Boss de masmorra especial | Pergaminhos de alto nível, drops únicos |

---

## Botania

**Conceito:** Magia baseada em flores que gera **Mana** e a usa para craftar materiais e itens avançados.

### Começando
1. Crafte uma **Lexica Botania** (livro + muda de árvore) — este é o guia do jogo e livro de receitas de tudo no mod
2. Encontre uma **Mystical Flower** no mundo (flores coloridas em qualquer bioma) — você vai precisar de muitas
3. Crafte um **Petal Apothecary** (pétalas de flores + paralelepípedos) — sua primeira estação de craftagem

### Geração de Mana: Flores Funcionais

Coloque flores geradoras perto de um **Mana Pool** (bacia de Livingrock) para enchê-lo com Mana.

| Flor | Fonte | Eficiência | Notas |
|------|-------|-----------|-------|
| **Daybloom** | Luz solar | Muito Baixa | Geração passiva somente durante o dia |
| **Hydroangeas** | Blocos de água adjacentes | Baixa | Passiva; precisa de água adjacente |
| **Endoflame** | Combustível caído (carvão, etc.) | Média | Flor inicial clássica |
| **Munchdew** | Blocos de folhas próximos | Média | Requer destruição de folhas |
| **Entropinnyum** | Explosões de TNT próximas | Alta | Precisa de fornecimento constante de TNT |
| **Kekimurus** | Blocos de bolo | Média-Alta | Requer fazenda de bolos |
| **Gourmaryllis** | Itens de comida variados | Alta | Melhor de mid-game; precisa de variedade |
| **Rosa Arcana** | Orbes de XP | Muito Alta | Ótimo no late game com fazendas de XP |
| **Spectrolus** | Lã de cores alternadas | Muito Alta | Requer fazenda de lã automatizada |

### Cadeia de Materiais Principais

```
Pure Daisy (converte blocos via Mana):
  Pedra → Livingrock
  Troncos → Livingwood

Processamento no Mana Pool:
  Ferro   → Lingote de Manasteel
  Diamante → Mana Diamond
  Ender Pearl → Mana Pearl

Terrestrial Agglomeration Plate (precisa de Mana Pool cheio embaixo):
  3× Manasteel + 3× Mana Pearl + 3× Mana Diamond → Lingote de Terrasteel
```

### Craftagem de Runas (Runic Altar)

Runas são necessárias para a maioria das receitas avançadas do Botania. O **Runic Altar** precisa de Mana e materiais específicos.

| Runa | Ingredientes | Uso |
|------|------------|-----|
| Runa do Ar | Penas + Mana | Runa elemental básica |
| Runa do Fogo | Blaze Powder + Mana | Runa elemental básica |
| Runa da Água | Garrafa d'Água + Mana | Runa elemental básica |
| Runa da Terra | Dirt/Cascalho + Mana | Runa elemental básica |
| Runa de Mana | 4× runas elementais + Manasteel | Runa combinada |
| Runa da Ira | Materiais de Wrath | Runas de combate |
| Runa da Inveja | Materiais específicos | Runas de encantamento |
| Runa da Preguiça | Materiais específicos | Runas de automação |
| Runa do Orgulho | Materiais específicos | Runas de prestígio |
| Runa da Gula | Materiais de comida | Runas de crescimento |
| Runa da Luxúria | Materiais vermelhos | Runas de colheita |

### Portal Alfheim e Troca Élfica

Veja [Dimensões e Portais](Dimensions-and-Portals.md#botania--portal-alfheim). Você não pode entrar no Alfheim — você troca jogando itens pelo portal.

Principais outputs das trocas Élficas: Lingotes de Elementium, Dreamwood, Pixie Dust, Dragonstone.

### Boss Gaia Guardian

O **Gaia Guardian** é o boss final do Botania. Requer:
1. Armadura completa de Terrasteel
2. **Gaia Mana Spreader** (spreader de Terrasteel)
3. **Gaia Spirit** (craftado após desbloquear Terrasteel completo)
4. A luta acontece em uma plataforma plana com beacon

Drops: **Gaia Spirit** (para craftar itens de endgame do Botania) e **Gaia Ingots**.

---

## Malum

**Conceito:** Magia de totem sombria alimentada por **Soulstone** coletada do mundo inferior.

### Começando
1. Encontre minério de **Soulstone** — nasce em todas as profundidades em biomas com energia do Underworld (biomas escuros, pantanosos ou corrompidos). Identificável por pedra com veias roxo-escuras.
2. Funda Soulstone → **Raw Soulstone** para craftagem
3. Construa um **Sanguine Altar** — estação central de rituais

### Craftagem de Totem
Malum usa postes de totem de madeira e Soulstone dispostos em padrões específicos no chão. Cada tipo de totem concede um efeito diferente:
- Totens de proteção
- Totens de amplificação de dano
- Totens de atração/repulsão de mobs

### Magia Ritual
Coloque itens no Sanguine Altar e realize rituais ativando-o com ofertas sacrificiais específicas. Receitas no JEI (pesquise "Sanguine Altar").

---

## Hexerei

**Conceito:** Feitiçaria clássica — preparo no caldeirão, alquimia herbal e voo de vassoura.

### Itens Principais

| Item | Como Obter | Uso |
|------|-----------|-----|
| **Mixing Cauldron** | Crafte com Ferro + Caldeirão | Estação principal de preparo |
| **Vassoura (Broom)** | Crafte com Palito + Penas + Blaze Rod | Voe como bruxa; atualizável |
| **Mirror of Obscurity** | Receita especial | Revela coisas ocultas |
| **Witch's Brew** | Caldeirão + ervas | Vários efeitos mágicos |

### Sistema de Ervas
Hexerei adiciona **Ervas de Bruxa** que crescem em biomas específicos. Seque-as em uma grelha de secagem, moa em um almofariz e pilão, depois prepare no Mixing Cauldron.

Ervas comuns e seus efeitos:
- **Belladonna** (florestas escuras) → Poções de Cegueira
- **Foxglove** (pradarias) → Poções relacionadas ao coração
- **Wolfsbane** (tundra) → Repelente de lobo
- **Mandrake Root** (pântanos) → Poções de cura forte

### Upgrades da Vassoura
Coloque itens na vassoura em uma grade de craftagem para adicionar upgrades:
- **Upgrade de Velocidade** — Blaze Powder
- **Upgrade de Altitude** — Phantom Membrane
- **Upgrade de Invisibilidade** — Poção de Invisibilidade

---

## Eidolon

**Conceito:** Invocação ritual, vinculação de alma e alquimia de Pewter.

### Começando
1. Crafte um **Arcane Crucible** (Ferro + Obsidiana + Blaze Rod) — para fundir Pewter
2. Crafte **Pewter** combinando Chumbo e Estanho no Arcane Crucible
3. Use Pewter para craftar ferramentas rituais básicas do Eidolon

### Sistema de Rituais
Eidolon usa **círculos rituais** desenhados no chão com Chalk:
1. Crafte **White Chalk** e desenhe o padrão do círculo especificado no JEI
2. Coloque os itens requeridos nos pontos de âncora do círculo
3. Clique direito no centro para ativar — consome itens e realiza o ritual

### Sistema de Soul Gem
- **Soul Gem** (vazia) — craftada de quartzo e Pewter
- **Capture um mob** matando-o com uma Soul Gem carregada equipada
- Use a alma armazenada para rituais de invocação ou para alimentar máquinas do Eidolon

### Rituais Principais
| Ritual | Resultado |
|--------|---------|
| Círculo de Vinculação | Invoca e vincula um Wraith ou Hollow |
| Ritual do Imortal | Previne a próxima morte (uso único) |
| Grande Obra Ritual | Desbloqueia conteúdo de endgame do Eidolon |

---

## Resumo da Progressão de Magia (Classe Arcano)

| Estágio | Foco |
|---------|------|
| **Início** | Ars Nouveau: Source Jar, primeiros feitiços, Worn Notebook |
| **Início-Meio** | Iron's Spellbooks: primeiro grimório, caça de pergaminhos |
| **Meio** | Botania: fazenda de Endoflame → Manasteel → Terrasteel |
| **Meio** | Ars Nouveau: Imbuement Chamber, Livro de Feitiços Tier 2 |
| **Meio-Late** | Hexerei: voo de vassoura, preparo de ervas |
| **Meio-Late** | Malum: sistema de totem, Sanguine Altar |
| **Late** | Eidolon: Pewter, círculos rituais, vinculação de Soul Gem |
| **Endgame** | Botania: portal Alfheim, Gaia Guardian, Elementium |
| **Endgame** | Ars Nouveau: livro de Archmage, feitiços definitivos |

---

*Próximo: [Guia de Tecnologia](Tech-Guide.md)*
