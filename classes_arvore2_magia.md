# classes_arvore2_magia.md

**Versão:** 3.6
**Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`
**Status da Árvore:** Completa (Básica, Inicial, Intermediária e Avançada Aprovadas)

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 2 (Magia)**, abrangendo do Rank Básico (`Aprendiz de Mago`) até todas as ramificações do Rank Avançado (`Mago de Magma` e `Mago de Gelo`). Conforme as regras vigentes, nenhuma passiva concede bônus de `Ataque` ou `Defesa` vinculado a uma classe ou elemento específico, e não existe ataque ou defesa elemental em **ELDORIA**.
> 

---

## 1. Aprendiz de Mago (`cls_aprendiz_mago`) — *Raiz da Árvore 2*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`6` no Nv. 0 até `42` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico (Especializada).
- **Identidade:** Iniciado nas artes arcanas que aprende a canalizar mana bruta e conjurar magias de curto e médio alcance. Evolui para `Mago`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **6** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **9** | **5** | **0** | **0** | **15** | **0** |
| **20** | 2 | **12** | **5** | **0** | **0** | **25** | **0** |
| **30** | 4 | **18** | **8** | **0** | **10** | **35** | **0** |
| **40** | 6 | **24** | **12** | **0** | **10** | **55** | **0** |
| **50** | 9 | **33** | **18** | **0** | **20** | **65** | **10** |
| **60** | 12 | **42** | **24** | **0** | **20** | **85** | **20** |
- **Habilidades/Magias de Classe (Aprovadas — Limites de Rank Básico):**
    - **Dardo Arcano** (`hab_dardo_arcano`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 3 Mana | Conjuração: Instantânea | Recarga: 1 turno | Alcance: Médio (1 alvo)*: `Ataque: +2`. Dispara um projétil condensado de mana pura contra um único alvo.
    - **Escudo de Mana Menor** (`hab_escudo_mana_menor`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Duração: 1 turno*: `Defesa: +2`. Projeta uma película translúcida de mana à frente do conjurador para amortecer impactos.
    - **Sopro Ígneo** (`hab_sopro_igneo`) — *Ativa (Magia) | Desbloqueio: Nv. 30 | Custo: 6 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Cone curto (Área)*: `Ataque: +3` *(Área)*. Libera uma rajada curta de chamas à frente, queimando alvos próximos.
    - **Meditação Arcana** (`hab_meditacao_arcana`) — *Passiva | Desbloqueio: Nv. 45 | Permanente (fora de combate)*: A meditação aprofunda a concentração e a sintonia do conjurador com a mana ambiente.
    - **Esfera de Fogo Menor** (`hab_esfera_fogo_menor`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 8 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Médio (1 alvo)*: `Ataque: +5`. Condensa mana ardente em uma esfera instável que explode ao atingir o alvo, chamuscando madeira e armaduras comuns sem demolir pedra.

---

## 2. Mago (`cls_mago`) — *Evolução Inicial da Árvore 2*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`12` no Nv. 0 até `66` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico (Especializada).
- **Identidade:** Conjurador pleno capaz de manipular mana em larga escala para destruir obstáculos sólidos, erguer barreiras arcanas e dominar conjurações avançadas. Evolui para `Mago de Fogo` ou `Mago de Água`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **12** | **5** | **0** | **0** | **25** | **0** |
| **10** | 4 | **18** | **8** | **0** | **10** | **35** | **0** |
| **20** | 6 | **24** | **12** | **0** | **10** | **55** | **0** |
| **30** | 9 | **33** | **18** | **0** | **20** | **75** | **0** |
| **40** | 12 | **42** | **24** | **0** | **20** | **95** | **10** |
| **50** | 16 | **54** | **32** | **0** | **30** | **125** | **10** |
| **60** | 20 | **66** | **40** | **0** | **30** | **155** | **20** |
- **Habilidades/Magias de Classe (Aprovadas — Salto Qualitativo Oficial):**
    - **Lança Arcana Perfurante** (`hab_lanca_arcana_perfurante`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 7 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo ou estrutura)*: `Ataque: +8`. Dispara uma lança de mana comprimida capaz de abrir uma brecha localizada em paredes resistentes de pedra.
    - **Barreira Prismática** (`hab_barreira_prismatica`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 9 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +7`. Ergue uma parede de energia arcana capaz de suportar um impacto que destruiria uma estrutura de pedra comum.
    - **Onda de Choque Arcana** (`hab_onda_choque_arcana`) — *Ativa (Magia) | Desbloqueio: Nv. 30 | Custo: 12 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área média ao redor ou à frente*: `Ataque: +7` *(Área)*. Libera um pulso expansivo de força mágica que empurra e fere todos os inimigos na zona.
    - **Fluxo Mental** (`hab_fluxo_mental`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*:qualquer magia conjurada (com custo mínimo de `1` Mana).
    - **Explosão Arcana** (`hab_explosao_elemental`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 16 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área pequena)*: `Ataque: +12` *(Área)*. Concentra mana densa que detona no ponto escolhido, estilhaçando rochas grandes e devastando alvos agrupados.

---

## 3. Mago de Fogo (`cls_mago_fogo`) — *Evolução Intermediária da Árvore 2 (Via Combustão)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`21` no Nv. 0 até `102` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico (Especializada).
- **Identidade:** Especialista em piromancia ofensiva, explosões de área e chamas concentradas de alto impacto destrutivo. Evolui para `Mago de Magma`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **21** | **10** | **0** | **10** | **40** | **0** |
| **10** | 8 | **30** | **16** | **0** | **10** | **70** | **0** |
| **20** | 12 | **42** | **24** | **0** | **20** | **100** | **0** |
| **30** | 16 | **54** | **32** | **0** | **20** | **130** | **10** |
| **40** | 21 | **69** | **42** | **0** | **30** | **170** | **10** |
| **50** | 26 | **84** | **52** | **0** | **30** | **210** | **20** |
| **60** | 32 | **102** | **64** | **0** | **40** | **250** | **30** |
- **Habilidades/Magias de Classe (Aprovadas):**
    - **Lança Flamejante** (`hab_lanca_flamejante`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 10 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo)*: `Ataque: +14`. Dispara um dardo comprimido de fogo intenso que perfura escudos comuns e calcina pontos específicos de armaduras.
    - **Manto de Brasas** (`hab_manto_brasas`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 11 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +9`. Envolve o conjurador em uma aura incandescente que amortece impactos e afasta atacantes próximos.
    - **Coluna de Fogo** (`hab_coluna_fogo`) — *Ativa (Magia) | Desbloqueio: Nv. 30 | Custo: 15 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Longo (Área média)*: `Ataque: +15` *(Área)*. Faz irromper um pilar vertical de chamas sob o ponto escolhido, atingindo todos os inimigos na zona.
    - **Combustão Concentrada** (`hab_afinidade_ignea`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `Ataque: +2` todas as magias conjuradas pelo personagem.
    - **Supernova Ígnea** (`hab_supernova_ignea`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 22 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +20` *(Área)*. Concentra uma esfera solar instável que detona em onda expansiva devastadora, demolindo construções comuns de pedra e dizimando grupos agrupados.

---

## 4. Mago de Água (`cls_mago_agua`) — *Evolução Intermediária da Árvore 2 (Via Fluidez e Controle)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`21` no Nv. 0 até `102` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Controle (Híbrida — 2 especialidades).
- **Identidade:** Mestre da hidromancia, capaz de disparar jatos de alta pressão, erguer muralhas líquidas defensivas e restringir a movimentação dos inimigos. Evolui para `Mago de Gelo`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **21** | **10** | **0** | **10** | **30** | **10** |
| **10** | 8 | **30** | **16** | **0** | **20** | **50** | **10** |
| **20** | 12 | **42** | **24** | **0** | **20** | **80** | **20** |
| **30** | 16 | **54** | **32** | **0** | **30** | **110** | **20** |
| **40** | 21 | **69** | **42** | **0** | **40** | **140** | **30** |
| **50** | 26 | **84** | **52** | **0** | **40** | **180** | **40** |
| **60** | 32 | **102** | **64** | **0** | **50** | **220** | **50** |
- **Habilidades/Magias de Classe (Aprovadas):**
    - **Jato de Alta Pressão** (`hab_jato_alta_pressao`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 10 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo)*: `Ataque: +13`. Dispara um feixe fino de água comprimida capaz de cortar madeira maciça e perfurar placas de pedra.
    - **Muralha de Maré** (`hab_muralha_mare`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 12 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +12`. Ergue uma cortina espessa de água densa que absorve impactos e amortece projéteis.
    - **Prisão Aquática** (`hab_prisao_aquatica`) — *Ativa (Magia/Controle) | Desbloqueio: Nv. 30 | Custo: 15 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (1 alvo) | Duração: 1 turno*: `Ataque: +11`. Envolve o alvo em uma esfera de água sob pressão que o imobiliza até o próximo turno.
    - **Fluidez Arcana** (`hab_fluidez_arcana`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Defesa: +3` permanente ao conjuradorqualquer magia conjurada (custo mínimo `1`).
    - **Tsunami Localizado** (`hab_tsunami_localizado`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 21 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +18` *(Área)*. Invoca uma onda torrencial que varre uma ampla zona à frente, arremessando inimigos e derrubando barreiras leves.

---

## 5. Mago de Magma (`cls_mago_magma`) — *Evolução Avançada da Árvore 2 (Via Mago de Fogo)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`36` no Nv. 0 até `156` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico (Especializada).
- **Identidade:** Ápice destrutivo da magia ígnea e telúrica, combinando calor extremo e rocha fundida para pulverizar fortificações, dizimar exércitos e remodelar o terreno.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **36** | **20** | **0** | **20** | **70** | **10** |
| **10** | 15 | **51** | **30** | **0** | **20** | **120** | **10** |
| **20** | 21 | **69** | **42** | **0** | **30** | **170** | **10** |
| **30** | 27 | **87** | **54** | **0** | **40** | **210** | **20** |
| **40** | 34 | **108** | **68** | **0** | **50** | **270** | **20** |
| **50** | 42 | **132** | **84** | **0** | **60** | **300** | **60** |
| **60** | 50 | **156** | **100** | **0** | **70** | **300** | **130** |

> *(Nota: Como o teto comum de modificador de atributo é `MOD_INT = 30` (`300` pontos), a partir do Nível 50 o excedente do orçamento é direcionado para `VIT` e `AGI`, aumentando a sobrevivência do conjurador no ápice comum).*
> 
- **Habilidades/Magias de Classe (Aprovadas — Teto Comum):**
    - **Lança de Magma** (`hab_lanca_magma`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo ou estrutura)*: `Ataque: +22`. Dispara um dardo espesso de rocha fundida que perfura armaduras pesadas e derrete estruturas de pedra no impacto.
    - **Crosta Vulcânica** (`hab_crosta_vulcanica`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 16 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +15`. Ergue placas flutuantes de basalto incandescente ao redor do conjurador, bloqueando ataques pesados e queimando atacantes corpo a corpo.
    - **Erupção Cataclísmica** (`hab_erupcao_cataclismica`) — *Ativa (Magia) | Desbloqueio: Nv. 30 | Custo: 24 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Longo (Área ampla)*: `Ataque: +28` *(Área)*. Faz o solo romper em gêiseres de lava em uma ampla região, atingindo todos os inimigos na área.
    - **Núcleo Vulcânico** (`hab_nucleo_vulcanico`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Todas as magias conjuradas pelo personagem recebem `Ataque: +4` adicional.
    - **Meteoro de Obsidiana** (`hab_meteoro_obsidiana`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 35 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +40` *(Área)*. Magia ápice da destruição comum (`30 MOD_INT + 15 MOD_ARMA + 40 MOD_HABILIDADE = 85`, atingindo o teto mágico comum), invocando uma massa colosal de magma sólido do céu capaz de reduzir a cascalho uma seção inteira de muralha reforçada.

---

## 6. Mago de Gelo (`cls_mago_gelo`) — *Evolução Avançada da Árvore 2 (Via Mago de Água)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`36` no Nv. 0 até `156` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Controle (Híbrida — 2 especialidades).
- **Identidade:** Mestre da criomancia, controle absoluto de campo de batalha, congelamento de alvos, esculturas glaciais e defesas cristalinas quase impenetráveis.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **36** | **20** | **0** | **20** | **60** | **20** |
| **10** | 15 | **51** | **30** | **0** | **30** | **100** | **20** |
| **20** | 21 | **69** | **42** | **0** | **40** | **140** | **30** |
| **30** | 27 | **87** | **54** | **0** | **50** | **190** | **30** |
| **40** | 34 | **108** | **68** | **0** | **60** | **240** | **40** |
| **50** | 42 | **132** | **84** | **0** | **70** | **280** | **70** |
| **60** | 50 | **156** | **100** | **0** | **90** | **300** | **110** |
- **Habilidades/Magias de Classe (Aprovadas — Teto Comum):**
    - **Estaca Glacial** (`hab_estaca_glacial`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo)*: `Ataque: +20`. Dispara uma lança de gelo eterno com ponta perfurante que atravessa escudos e estilhaça ao atingir o alvo.
    - **Fortaleza de Cristal** (`hab_fortaleza_cristal`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 17 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +19`. Ergue uma cúpula ou muralha espessa de gelo arcano translúcido capaz de deter ataques devastadores de Rank Avançado.
    - **Nova Congelante** (`hab_nova_congelante`) — *Ativa (Magia/Controle) | Desbloqueio: Nv. 30 | Custo: 22 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área média ao redor ou à distância | Duração: 1 turno*: `Ataque: +22` *(Área)*. Detona uma onda de frio extremo que fere todos os inimigos na zona e congela seus pés ao solo até o próximo turno.
    - **Domínio do Zero Absoluto** (`hab_dominio_zero_absoluto`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `Ataque: +3` e `Defesa: +3` todas as magias conjuradas pelo personagem.
    - **Julgamento Glacial** (`hab_julgamento_glacial`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 33 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +40` *(Área)*. Faz despencar uma geleira colossal sobre a zona alvo (`30 MOD_INT + 15 MOD_ARMA + 40 MOD_HABILIDADE = 85`, atingindo o teto mágico comum), pulverizando estruturas fortificadas e soterrando inimigos em gelo sólido.