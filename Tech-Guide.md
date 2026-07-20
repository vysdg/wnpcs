# Guia de Tecnologia

Progressão completa de todos os mods de tecnologia no WNPCS. Este guia é principalmente para a classe **Artífice**, mas qualquer classe pode acessar esses sistemas.

---

## Create 0.5.1

**Conceito:** Automação cinética alimentada por força rotacional — sem eletricidade, apenas engrenagens, eixos e engenharia inteligente.

> WNPCS usa Create **0.5.1.j** (não a 6.x). Todas as receitas e mecânicas abaixo são para a 0.5.1.

### Conceitos Principais

- **Stress** — cada máquina rotativa consome Stress Units (SU). Sua fonte de energia precisa produzir SU suficiente.
- **RPM** — máquinas precisam de RPM mínimo para funcionar. Proporções de engrenagem (Gearbox, Large/Small Cog) mudam o RPM.
- **Direção de Rotação** — horário vs anti-horário importa para algumas máquinas.

### Fontes de Energia (por capacidade de SU)

| Fonte | Capacidade de SU | Como Construir |
|-------|-----------------|----------------|
| Hand Crank | 32 SU | Crafte + coloque; alimentado pelo jogador |
| Water Wheel | 256 SU | Coloque em água corrente (fluxo 2×2 = máximo) |
| Windmill Bearing | Até 1.024 SU | Blocos de Windmill Sail conectados ao Bearing; precisa de céu aberto |
| Steam Engine | 1.024 SU | Requer Blaze Burner + entrada de Água |
| Furnace Engine | Variável | Colocado em um forno aceso |

### Estágio 1 — Começando (Era do Ferro)

**Objetivo:** Press básico, moedor e sistema de esteira.

Máquinas essenciais iniciais:
1. **Mechanical Press** (precisa de força rotacional acima) — comprime e estampa itens
2. **Millstone** (precisa de rotação abaixo) — mói minérios e itens em pó
3. **Mechanical Mixer** (sobre uma Basin) — mistura fluidos e itens; necessário para ligas

Receita chave inicial: `Andesite Alloy` = Andesita + Nugget de Ferro prensados juntos → usado em quase toda máquina do Create.

### Estágio 2 — Brass (Era do Bronze)

**Objetivo:** Produzir Brass para desbloquear componentes avançados.

1. Mine **Zinco** (Y -63 a 70) — essencial para Brass
2. Mine **Cobre** (abundante no Overworld)
3. Derreta ambos em um **Mechanical Mixer** sobre uma **Blaze Burner** aquecida na Basin
4. `Lingote de Zinc + Lingote de Cobre (aquecido) → Lingote de Brass`

Brass desbloqueia:
- **Brass Casing** — para Trens
- **Sequenced Gearshift** — lógica de automação
- **Display Link** — leituras digitais
- **Precision Mechanism** — craftagem automatizada complexa

### Estágio 3 — Linhas de Processamento

Monte linhas de produção por esteira usando:
- **Conveyor Belt** — transporta itens horizontalmente
- **Chute** — transporta itens verticalmente
- **Funnel** — extrai/insere itens de esteiras para inventários
- **Mechanical Arm** — roteamento de itens multi-direcional
- **Depot** — estação de processamento de item único

**Exemplo: Linha de Processamento de Ferro 2×**
```
Baú → Funnel (extrair) → Esteira → Millstone → Esteira → Funnel (inserir) → Forno
```
Isso mói Minério de Ferro → Pó de Ferro → funde → 2× Lingotes de Ferro.

### Estágio 4 — Manuseio de Fluidos

- **Fluid Pipe** — transporta fluidos
- **Mechanical Pump** — move fluidos contra a gravidade
- **Spout** — despeja fluidos sobre itens em uma esteira
- **Basin** — recipiente para receitas de mistura com fluidos
- **Fluid Tank** — armazena grandes volumes de fluido

Use fluidos para: Lavagem (remove pedra de minérios para subprodutos), liga de Brass, processamento de mel.

### Estágio 5 — Trens

O sistema de trens é a joia de coroa da automação late-game do Create 0.5.1.

Requisitos:
1. **Train Tracks** (Andesite Alloy + Ferro + Cascalho)
2. **Train Signal** (para roteamento em múltiplas linhas)
3. **Schedule Board** — programa rotas de trem
4. **Steam Locomotive** (Brass + Aço + Blaze Burner)
5. Combustível: Carvão, Blaze Cakes ou Biodiesel

Trens podem carregar contêineres de carga e passageiros. Construa uma rede conectando suas bases.

---

## Immersive Engineering

**Conceito:** Tecnologia industrial realista com fios físicos, estruturas multibloco e manual do Engineer's Manual.

> Crafte o **Engineer's Manual** (livro + alavanca) no seu primeiro dia. É o guia do jogo para cada receita de multibloco.

### Tier 1 — Essenciais do Engenheiro

| Item | Propósito |
|------|----------|
| **Engineer's Workbench** | Necessário para alguns crafts do IE |
| **Wooden Crates** | Melhor armazenamento no início |
| **Jerrycan** | Transporte de fluidos |
| **Voltmeter** | Verifica conexões de fios |

### Tier 2 — Máquinas Básicas

| Multibloco | O que Faz | Benefício |
|-----------|----------|----------|
| **Crusher** | Mói minérios em pó | 2× output de minério + subprodutos |
| **Metal Press** | Faz placas, hastes, fios | Necessário para fiação |
| **Assembler** | Auto-crafta receitas | Produção automatizada |
| **Squeezer** | Pressiona plantas em óleo | Produção de Biodiesel |
| **Fermenter** | Faz Etanol de matéria vegetal | Passo 2 do Biodiesel |

### Geração de Energia

| Gerador | Combustível | Saída RF/t |
|---------|-------------|-----------|
| **Windmill** | Vento (pás 3×3) | 80 RF/t |
| **Watermill** | Água corrente | 120 RF/t |
| **Thermoelectric Generator** | Diferencial de temperatura | Até 480 RF/t |
| **Biodiesel Generator** | Biodiesel | 4.096 RF/t |

**Produção de Biodiesel:** Squeezer (sementes de planta → Óleo de Planta) + Fermenter (plantações → Etanol) → Refinery (óleo + etanol → Biodiesel).

### Tier 3 — Multiblocos Avançados

| Multibloco | Função |
|-----------|--------|
| **Arc Furnace** | Liga de alto tier (Aço, Constantan, etc.) |
| **Blast Furnace** | Faz Aço de Ferro + Coal Coke |
| **Coke Oven** | Converte Carvão em Coal Coke + Creosote Oil |
| **Excavator** | Perfuradora massiva de mineração; precisa de Minerais no chunk |
| **Lightning Rod** | Captura raios para RF |

### Sistema de Fiação
IE usa conexões físicas de fio:
- **LV Wire** (Baixa Tensão) — até 2.048 RF/t
- **MV Wire** (Média Tensão) — até 8.192 RF/t
- **HV Wire** (Alta Tensão) — até 32.768 RF/t

Coloque **Connectors** em máquinas e blocos, depois clique direito com um rolo de fio para conectá-los.

### Armas
- **Revolver** — carrega cartuchos customizados; altamente customizável
- **Railgun** — dispara pinos de metal; dano extremo; precisa de banco de capacitores
- **Chemical Thrower** — como um lança-chamas; funciona com múltiplos fluidos
- **Skyhook** — gancho de agarrar para traversal

---

## Thermal Series

**Conceito:** Máquinas RF de 4 tiers atualizáveis com augments modulares para cada tipo de máquina.

### Tiers das Máquinas

Todas as máquinas Thermal podem ser atualizadas adicionando Augments:

| Tier | Material do Augment | Velocidade | Eficiência |
|------|--------------------|-----------|-----------| 
| Básico | — | 1× | 1× |
| Hardened | Invar | 2× | 1,1× |
| Reinforced | Enderium Base | 4× | 1,2× |
| Resonant | Signalum/Enderium | 8× | 1,5× |

### Máquinas Principais

| Máquina | Função | Receita Chave |
|---------|--------|--------------|
| **Pulverizer** | Mói minérios em pó (2× output + bônus) | Triture minérios para output secundário bônus |
| **Induction Smelter** | Liga metais (Bronze, Invar, Enderium) | Precisa de augment Flux Crystal para melhor output |
| **Centrifuge** | Separa materiais misturados | Mel → Favo + Beeswax |
| **Fluid Transposer** | Infunde itens com fluido | Faz pó de Cryotheum, Pyrotheum |
| **Redstone Furnace** | Forno RF rápido | 4× mais rápido que o vanilla |
| **Creature Smelter** | Converte drops de mob | Faz itens únicos de drops de mob |

### Tipos de Dínamo (Geração de Energia)

| Dínamo | Combustível | RF/t Base |
|--------|------------|----------|
| **Stirling Dynamo** | Combustível sólido (carvão, madeira) | 40 RF/t |
| **Steam Dynamo** | Água + vapor | 80 RF/t |
| **Magmatic Dynamo** | Lava | 200 RF/t |
| **Compression Dynamo** | Combustível fluido (Nafta, etc.) | 400 RF/t |
| **Lapidary Dynamo** | Gemas (Quartzo, Lápis, etc.) | 400 RF/t |
| **Numismatic Dynamo** | Moedas / itens de moeda | 800 RF/t |

Adicione **Coil Augments** nos dínamos para aumentar o output base em até 4×.

---

## Applied Energistics 2 (AE2)

**Conceito:** Armazenamento digital de itens e autocrafting — armazene milhões de itens em uma única matriz de drives e autocrafte receitas complexas automaticamente.

### Começando

Primeiro, você precisa de **Certus Quartz**:
- Mine **Minério de Certus Quartz** em Y 12–74 no Overworld
- Ou use um **Quartz Growth Accelerator** colocado ao lado de um **Certus Quartz Bud** na água para cultivar mais

Depois crafte:
1. **Quartz Glass** (4× Certus Quartz + Vidro)
2. **Charged Certus Quartz** (Certus Quartz em Relâmpago — ou encontrado perto de veios raramente)
3. **Fluix Crystal** — combine na água: Charged Certus + Quartz do Nether + Redstone → dropa Fluix Crystal

### Configuração da Rede

| Bloco | Propósito |
|-------|----------|
| **ME Controller** | Coração da rede; coloque primeiro |
| **ME Drive** | Unidade de armazenamento; contém Storage Cells |
| **Storage Cell** (1k/4k/16k/64k/256k) | Armazena itens digitalmente |
| **ME Terminal** | Acesse/pesquise todo seu armazenamento |
| **ME Import Bus** | Puxa itens de inventários externos para a rede |
| **ME Export Bus** | Empurra itens da rede para inventários externos |
| **Quartz Fiber** | Cabo passivo; sem uso de canal |
| **ME Cable (Fluix)** | Cabo padrão; 8 canais por cabo |
| **ME Dense Cable** | 32 canais por cabo |

### Sistema de Canais

Cada dispositivo na rede usa um **canal** (como uma porta USB). Um cabo carrega 8 canais; Dense Cable carrega 32. Se exceder a capacidade de canal, alguns dispositivos param de funcionar.

**Dica:** Use **Fluix Quartz Cable** para a maioria das conexões e **Dense Cable** para hubs de alto tráfego. Um Controller fornece 8 canais por face × 6 faces = 48 canais antes da expansão.

### Autocrafting

1. Crafte um **Molecular Assembler** — esta é a máquina de craftagem
2. Crafte um **ME Pattern Provider** — armazena padrões de craftagem
3. Escreva padrões usando um **Pattern Encoding Terminal**
4. Conecte o Assembler ao lado do Pattern Provider
5. Clique direito no ME Terminal e selecione Craft → itens serão auto-craftados

**Autocrafting multi-passo:** AE2 pode encadear receitas automaticamente. Configure um padrão para Lingote de Ferro → configure um padrão para Picareta de Ferro — ele minerará ferro e craftará a picareta em um clique.

### P2P Tunnels (Point-to-Point)

P2P Tunnels permitem enviar canais (ou itens/fluidos) através de uma única conexão de cabo por longas distâncias. Clique direito em um P2P tunnel com o Quartz Wrench para vincular pares de tunnel.

---

## Mekanism

**Conceito:** O mod de tecnologia mais avançado do pack — processamento de minério 5×, produção química, energia nuclear e a ferramenta de mineração definitiva.

### Começando

1. Mine **Osmium** (Y -64 a 64) — é a espinha dorsal da craftagem do Mekanism
2. Crafte um **Basic Control Circuit** (Osmium + Redstone)
3. Crafte um **Basic Energy Cube** — armazena energia RF
4. Construa uma **Energy Tablet** para alimentar sua primeira máquina

### Tier 1 — Máquinas Básicas

| Máquina | Função |
|---------|--------|
| **Basic Crusher** | Transforma minério em pó (2× output) |
| **Basic Enrichment Chamber** | Converte pó em Enriched Shards |
| **Basic Purification Chamber** | Limpa minérios com Oxigênio |
| **Basic Metallurgic Infuser** | Infunde materiais (Ferro + Carbono → Aço) |

### Cadeia de Processamento de Minério (Multiplicador 5×)

Configure cada estágio em ordem. Cada estágio requer o anterior:

```
Estágio 1 — 2× (Basic Crusher):
  1 Minério de Ferro Bruto → 2 Pó de Ferro → funda → 2 Lingotes de Ferro

Estágio 2 — 3× (Purification Chamber + Crusher + Enrichment Chamber):
  1 Minério de Ferro Bruto + gás Oxigênio
  → Clumps → Dirty Dust → Pó de Ferro
  → funda → 3 Lingotes de Ferro

Estágio 3 — 4× (+ Chemical Injection Chamber):
  1 Minério de Ferro Bruto + gás Hydrogen Chloride
  → Shards → Clumps → Dirty Dust → Dust → funda → 4 Lingotes de Ferro

Estágio 4 — 5× (+ Chemical Dissolution Chamber):
  1 Minério de Ferro Bruto + Ácido Sulfúrico
  → Slurry → Clean Slurry → Crystals → Shards → ... → 5 Lingotes de Ferro
```

Produção de gás:
- **Oxigênio** — Electrolytic Separator com água
- **Hidrogênio** — mesmo separator, outro output
- **Hydrogen Chloride** — Combine Hidrogênio + Cloro no Chemical Infuser
- **Ácido Sulfúrico** — Requer Chemical Oxidizer + Enxofre (de sílex/cascalho)

### Geração de Energia

| Gerador | Saída | Combustível |
|---------|-------|------------|
| **Heat Generator** | 40 RF/t | Calor passivo da lava |
| **Solar Generator** | 60 RF/t | Luz solar |
| **Advanced Solar** | 300 RF/t | Luz solar (bloco completo) |
| **Wind Turbine** | 60-480 RF/t | Vento (dependente de altura) |
| **Bio Generator** | 350 RF/t | Biomassa |
| **Gas Burning Generator** | 6.000 RF/t | Hidrogênio/Etileno |
| **Fission Reactor** | 100.000+ RF/t | Combustível nuclear (Fissile Fuel) |
| **Fusion Reactor** | 1.000.000+ RF/t | D-T Fuel (endgame extremo) |

### Meka-Suit (Armadura de Endgame)
O **Meka-Suit** é a armadura definitiva do pack:
- Traje completo com upgrades modulares
- Mochila a jato, sistema de voo
- Proteção ambiental (radiação, fogo, afogamento)
- HUD integrado

### Mekatool (Mineração)
O **Mekatool** minera em uma grade 3×3 ou até 9×9, alimentado por RF. Adicione upgrade de Vein Mining para extração em massa de minérios.

---

## Resumo da Progressão de Tecnologia (Classe Artífice)

| Estágio | Foco |
|---------|------|
| **Início** | Create: Water Wheel, Press, Millstone, Andesite Alloy |
| **Início-Meio** | Create: Produção de Brass (Zinc + Cobre), linhas de esteira |
| **Meio** | Immersive Engineering: Crusher (2× minérios), Coke Oven, grade de fios |
| **Meio** | Thermal Series: Pulverizer, Induction Smelter, Magmatic Dynamo |
| **Meio** | AE2: ME Controller + configuração de Storage, autocrafting básico |
| **Late** | Mekanism: Processamento de minério Tier 1-3, Reator de Fissão |
| **Late** | Create: Rede de trens conectando bases |
| **Endgame** | Mekanism: Processamento de minério 5× + Meka-Suit + Reator de Fusão |
| **Endgame** | AE2: Rede P2P completa, autocrafting em massa, Storage Cells 256k |

---

*Próximo: [Combate e Bosses](Combat-and-Bosses.md)*
