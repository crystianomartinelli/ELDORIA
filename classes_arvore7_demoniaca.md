# classes_arvore7_demoniaca.md

**Versão:** 1.3 | **Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`
**Status da Árvore:** Completa (Básica, Inicial, Intermediária e Avançada Aprovadas)

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 7 (Demoníaca)**, desmembrada da antiga Árvore 5. Abrange desde o Rank Básico (`Cultista`) até as ramificações do Rank Avançado (`Hierofante Abissal` e `Avatar Abissal`), operando estritamente sob o sistema unificado de `Ataque` e `Defesa` de `regras_sistema.md`.
> 

---

## Mapa de Evolução da Árvore 7

- **Rank Básico (Despertar):** `Cultista` *(libera a capacidade de trocar/evoluir classes de outras pessoas que atendam aos requisitos)*
- **Rank Inicial:**
    - `Ritualista` *(via Conjuração e Rituais)*
    - `Fanático` *(via Fervor e Combate Corpo a Corpo)*
- **Rank Intermediário:**
    - `Sacerdote Sombrio` *(evolução de `Ritualista`)*
    - `Demonólogo` *(evolução de `Fanático` — características Eldritch e transformação corporal demoníaca em combate)*
- **Rank Avançado (Teto Comum):**
    - `Hierofante Abissal` *(evolução de `Sacerdote Sombrio`)*
    - `Avatar Abissal` *(evolução de `Demonólogo` — ápice da metamorfose Eldritch e combate corpo a corpo)*

---

## 1. Cultista (`cls_cultista`) — *Raiz da Árvore 7*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`6` no Nv. 0 até `42` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Iniciado nos dogmas profanos que canaliza energia sombria básica e detém conhecimento ritualístico singular para conduzir a conversão ou evolução de classe de terceiros. Evolui para `Ritualista` ou `Fanático`.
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
| **40** | 6 | **24** | **12** | **0** | **10** | **45** | **10** |
| **50** | 9 | **33** | **18** | **0** | **20** | **60** | **10** |
| **60** | 12 | **42** | **24** | **0** | **20** | **80** | **20** |
- **Habilidades/Magias de Classe (Aprovadas — Limites de Rank Básico):**
    - **Toque Corrosivo** (`hab_toque_corrosivo`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 3 Mana | Conjuração: Instantânea | Recarga: 1 turno | Alcance: Curto a Médio (1 alvo)*: `Ataque: +2`. Dispara um feixe de energia profana que queima a carne e corrói couro comum.
    - **Véu Profano** (`hab_veu_profano`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Duração: 1 turno*: `Defesa: +2`. Envolve o usuário em fumaça densa e escura que desvia golpes e projéteis leves.
    - **Oferenda de Sangue** (`hab_oferenda_sangue`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 6 PV | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Pessoal*: Converte vitalidade própria em energia arcana, restaurando imediatamente `10` pontos de `MANA` (limitado à MANA Máxima).
    - **Rito de Iniciação Profana** (`hab_rito_iniciacao_profana`) — *Especial / Passiva | Desbloqueio: Nv. 45 | Permanente (fora de combate)*: Libera a capacidade ritualística de conduzir a troca ou evolução de classe de outra pessoa, desde que o alvo atenda integralmente aos requisitos e critérios oficiais da nova classe.
    - **Chama Negra Menor** (`hab_chama_negra_menor`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 8 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Médio (1 alvo)*: `Ataque: +5`. Conjura uma labareda sombria que consome o alvo com calor intenso, sem demolir estruturas de pedra.

---

## 2. Ritualista (`cls_ritualista`) — *Evolução Inicial da Árvore 7 (Via Conjuração)*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`12` no Nv. 0 até `66` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Controle (Híbrida — 2 especialidades).
- **Identidade:** Evolução arcana de `Cultista`, especializada em traçar selos no ar, invocar projeções sombrias de longo alcance e restringir movimentos inimigos. Evolui para `Sacerdote Sombrio`.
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
| **50** | 16 | **54** | **32** | **0** | **30** | **120** | **10** |
| **60** | 20 | **66** | **40** | **0** | **30** | **150** | **20** |
- **Habilidades/Magias de Classe (Aprovadas — Salto Qualitativo):**
    - **Lança Abissal** (`hab_lanca_abissal`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 7 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo ou estrutura)*: `Ataque: +8`. Dispara uma estaca de energia sombria comprimida capaz de perfurar escudos comuns e abrir brechas localizadas em pedra sólida.
    - **Círculo de Contenção Sombria** (`hab_circulo_contencao_sombria`) — *Ativa (Magia) | Desbloqueio: Nv. 15 | Custo: 9 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +7`. Ergue runas flutuantes ao redor do conjurador que absorvem impactos equivalentes à destruição de pedra comum.
    - **Grilhões das Trevas** (`hab_grilhoes_trevas`) — *Ativa (Magia/Controle) | Desbloqueio: Nv. 30 | Custo: 11 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (1 alvo) | Duração: 1 turno*: `Ataque: +6`. Faz emergir correntes sombrias do solo que prendem o alvo até o próximo turno.
    - **Selo de Canalização** (`hab_selo_canalizacao`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: reduz em `1` o custo de todas as magias conjuradas (custo mínimo `1`) e concede `Ataque: +2` em magias de alvo único.
    - **Detonação Profana** (`hab_detonacao_profana`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 16 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área pequena)*: `Ataque: +12` *(Área)*. Faz um glifo ritualístico explodir sob os inimigos agrupados, estilhaçando rochas grandes na zona.

---

## 3. Fanático (`cls_fanatico`) — *Evolução Inicial da Árvore 7 (Via Combate e Fervor)*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`16` no Nv. 0 até `88` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Combatente zelote de linha de frente que infunde vigor sombrio no próprio corpo e arma para avançar sem hesitação, drenando vitalidade e fortalecendo aliados próximos. Evolui para `Demonólogo`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e médias.
    - **Escudos:** Permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **16** | **5** | **10** | **5** | **10** | **0** |
| **10** | 4 | **24** | **8** | **20** | **5** | **15** | **0** |
| **20** | 6 | **32** | **12** | **30** | **10** | **20** | **0** |
| **30** | 9 | **44** | **18** | **40** | **15** | **30** | **10** |
| **40** | 12 | **56** | **24** | **55** | **20** | **40** | **10** |
| **50** | 16 | **72** | **32** | **70** | **25** | **50** | **20** |
| **60** | 20 | **88** | **40** | **90** | **30** | **60** | **20** |
- **Habilidades/Magias de Classe (Aprovadas — Salto Qualitativo):**
    - **Golpe Profano** (`hab_golpe_profano`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 5 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +7`. Desfere um ataque carregado de energia sombria capaz de partir escudos comuns e abrir rachaduras em pedra sólida.
    - **Pele Endurecida pelo Fervor** (`hab_pele_fervor`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 6 Mana | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +5`. Enrijece os músculos com mana densa para suportar impactos que derrubariam um guerreiro comum.
    - **Cântico de Sangue** (`hab_cantico_sangue`) — *Ativa (Suporte) | Desbloqueio: Nv. 30 | Custo: 9 Mana | Recarga: 3 turnos | Alcance: Área curta ao redor | Duração: 2 turnos*: Concede `Ataque: +3` a si mesmo e aos aliados próximos durante o combate.
    - **Fervor Sombrio** (`hab_fervor_sombrio`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Sempre que o Fanático causar dano corpo a corpo (`Dano Final > 0`), restaura `3` pontos de `PV` (uma vez por turno).
    - **Investida Sacrificial** (`hab_investida_sacrificial`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 11 Mana | Recarga: 4 turnos | Alcance: Curto avanço frontal (1 alvo)*: `Ataque: +10`. Arremessa-se contra o inimigo em explosão de força sombria, estilhaçando barreiras de pedra no impacto.

---

## 4. Sacerdote Sombrio (`cls_sacerdote_sombrio`) — *Evolução Intermediária da Árvore 7 (Via Ritualista)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`21` no Nv. 0 até `102` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Evolução direta de `Ritualista`. Autoridade litúrgica dos cultos abissais, capaz de invocar maldições devastadoras, drenar forças vitais à distância e sustentar aliados com barreiras e regeneração sombria. Evolui para `Hierofante Abissal`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **21** | **10** | **0** | **10** | **30** | **10** |
| **10** | 8 | **30** | **16** | **0** | **10** | **60** | **10** |
| **20** | 12 | **42** | **24** | **0** | **20** | **90** | **10** |
| **30** | 16 | **54** | **32** | **0** | **20** | **120** | **20** |
| **40** | 21 | **69** | **42** | **0** | **30** | **150** | **30** |
| **50** | 26 | **84** | **52** | **0** | **30** | **190** | **40** |
| **60** | 32 | **102** | **64** | **0** | **40** | **230** | **50** |
- **Habilidades/Magias de Classe (Aprovadas):**
    - **Dardo de Maldição** (`hab_dardo_maldicao`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 10 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo)*: `Ataque: +16`. Dispara um raio condensado de energia corrompida que perfura defesas leves com impacto concentrado.
    - **Égide das Trevas** (`hab_egide_trevas`) — *Ativa (Magia/Suporte) | Desbloqueio: Nv. 15 | Custo: 12 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (Si mesmo ou 1 aliado) | Duração: 2 turnos*: `Defesa: +11`. Envolve o alvo escolhido em uma cúpula de sombras sólidas.
    - **Transfusão Abissal** (`hab_transfusao_abissal`) — *Ativa (Magia/Cura) | Desbloqueio: Nv. 30 | Custo: 15 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (1 inimigo e 1 aliado)*: Causa `Ataque: +11` ao inimigo e restaura `Cura: +12` (`+ MOD_ARMA + MOD_INT + MOD_HABILIDADE`) ao aliado escolhido.
    - **Liturgia Profana** (`hab_liturgia_profana`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `Ataque: +2` e `Defesa: +2` os efeitos de todas as magias e habilidades sombrias conjuradas pelo personagem.
    - **Anátema das Sombras** (`hab_anatema_sombras`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 21 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +18` *(Área)*. Libera uma onda expansiva de energia abissal que devasta inimigos agrupados e demole estruturas comuns.

---

## 5. Demonólogo (`cls_demonologo`) — *Evolução Intermediária da Árvore 7 (Via Fanático — Eldritch)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate (Especializada — Metamorfose Eldritch).
- **Identidade:** Evolução direta de `Fanático`. Guerreiro mutagênico de estética **Eldritch** que deforma e transforma partes do próprio corpo em membros demoníacos — garras quitinosas, tentáculos cortantes, couraças abissais e asas membranosas — para lutar em combate direto. Evolui para `Avatar Abissal`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e médias *(ou combate desarmado mediante transformação corporal)*.
    - **Escudos:** Permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas, para não impedir a mutação corporal)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **15** | **10** | **15** | **10** |
| **10** | 8 | **50** | **16** | **30** | **10** | **20** | **20** |
| **20** | 12 | **70** | **24** | **40** | **20** | **40** | **20** |
| **30** | 16 | **90** | **32** | **60** | **20** | **50** | **30** |
| **40** | 21 | **115** | **42** | **80** | **30** | **60** | **40** |
| **50** | 26 | **140** | **52** | **100** | **30** | **80** | **50** |
| **60** | 32 | **170** | **64** | **120** | **40** | **100** | **60** |

> *(Nota: Por possuir `FOR` e `INT` ativos simultaneamente, ambos os modificadores somam-se na fórmula unificada de `Ataque Total`, refletindo a fusão entre força muscular mutada e energia demoníaca).*
> 
- **Habilidades de Classe (Aprovadas — Metamorfose Eldritch):**
    - **Garras do Abismo** (`hab_garras_abismo`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 1 | Custo: 7 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +10`. Transmuta instantaneamente os braços e mãos em garras demoníacas alongadas de quitina negra que dilaceram escudos e placas de pedra.
    - **Carapaça Quitinoso-Abissal** (`hab_carapaca_abissal`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 15 | Custo: 9 Mana | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +9`. Faz emergir placas ósseas e escamas demoníacas sobre a pele, bloqueando impactos pesados sem comprometer a mobilidade.
    - **Tentáculos Flagelantes** (`hab_tentaculos_flagelantes`) — *Ativa (Metamorfose/Controle) | Desbloqueio: Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Alcance: Curto a Médio (1 alvo) | Duração: 1 turno*: `Ataque: +9`. Projeta tentáculos musculosos das costas ou ombros que chicoteiam e enredam o oponente até o próximo turno.
    - **Fisiologia Eldritch** (`hab_fisiologia_eldritch`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Defesa: +2` permanente devido à densidade sobrenatural dos tecidos mutados e apresenta regeneração corporal visível durante a metamorfose.
    - **Forma Híbrida Demoníaca** (`hab_forma_hibrida_demoniaca`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Alcance: Área curta frontal*: `Ataque: +13` *(Área)*. Expande temporariamente chifres, cauda espinhosa e membros monstruosos para executar uma investida dilacerante contra todos os inimigos próximos.

---

## 6. Hierofante Abissal (`cls_hierofante_abissal`) — *Evolução Avançada da Árvore 7 (Via Sacerdote Sombrio)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`36` no Nv. 0 até `156` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Combate mágico e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Ápice comum da liturgia profana (evolução de `Sacerdote Sombrio`). Sumo-sacerdote do abismo capaz de invocar calamidades sombrias no teto arcano (`85`), drenar exércitos e erguer santuários de proteção impenetráveis.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Vestes e mantos leves *(sem armaduras físicas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **36** | **20** | **0** | **20** | **60** | **20** |
| **10** | 15 | **51** | **30** | **0** | **20** | **110** | **20** |
| **20** | 21 | **69** | **42** | **0** | **30** | **160** | **20** |
| **30** | 27 | **87** | **54** | **0** | **40** | **200** | **30** |
| **40** | 34 | **108** | **68** | **0** | **50** | **250** | **40** |
| **50** | 42 | **132** | **84** | **0** | **60** | **290** | **70** |
| **60** | 50 | **156** | **100** | **0** | **70** | **300** | **130** |
- **Habilidades/Magias de Classe (Aprovadas — Teto Comum):**
    - **Raio do Vazio** (`hab_raio_vazio`) — *Ativa (Magia) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 alvo ou estrutura)*: `Ataque: +24`. Dispara um feixe de escuridão concentrada que desintegra barreiras físicas.
    - **Santuário Profano** (`hab_santuario_profano`) — *Ativa (Magia/Suporte) | Desbloqueio: Nv. 15 | Custo: 17 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Área média ao redor | Duração: 2 turnos*: `Defesa: +16`. Projeta uma cúpula ritualística que protege o conjurador e aliados próximos contra ataques devastadores.
    - **Colheita de Almas** (`hab_colheita_almas`) — *Ativa (Magia/Cura) | Desbloqueio: Nv. 30 | Custo: 22 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Longo (Área)*: Causa `Ataque: +22` *(Área)* nos inimigos da zona e restaura `Cura: +18` (`+ MOD_ARMA + MOD_INT + MOD_HABILIDADE`) no conjurador ou em um aliado à escolha.
    - **Soberania do Culto** (`hab_soberania_culto`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: aumenta em `Ataque: +3` e `Defesa: +3` todas as magias do usuário e reduz em `1` o custo de qualquer magia (custo mínimo `1`).
    - **Eclipse Apocalíptico** (`hab_eclipse_apocaliptico`) — *Ativa (Magia) | Desbloqueio: Nv. 60 | Custo: 34 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área)*: `Ataque: +40` *(Área)*. Abre uma fenda sombria no céu que faz desabar um pilar de energia abissal (`30 MOD_INT + 15 MOD_ARMA + 40 MOD_HABILIDADE = 85`, atingindo o teto mágico comum), pulverizando muralhas reforçadas e aniquilando formações inteiras.

---

## 7. Avatar Abissal (`cls_avatar_abissal`) — *Evolução Avançada da Árvore 7 (Via Demonólogo — Ápice Eldritch)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate (Especializada — Metamorfose Eldritch Suprema).
- **Identidade:** Ápice comum da mutação demoníaca (evolução de `Demonólogo`). O corpo torna-se um instrumento vivo de horror Eldritch, capaz de manifestar múltiplas extremidades monstruosas, lâminas ósseas colossais e carapaças abissais que atingem o teto marcial comum (`75`).
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e médias *(ou combate corporal mediante membros mutados)*.
    - **Escudos:** Permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **30** | **20** | **30** | **20** |
| **10** | 15 | **85** | **30** | **50** | **20** | **50** | **30** |
| **20** | 21 | **115** | **42** | **70** | **30** | **70** | **40** |
| **30** | 27 | **145** | **54** | **90** | **40** | **90** | **50** |
| **40** | 34 | **180** | **68** | **120** | **40** | **110** | **70** |
| **50** | 42 | **220** | **84** | **150** | **50** | **130** | **90** |
| **60** | 50 | **260** | **100** | **180** | **60** | **150** | **110** |

> *(Nota: No Nível 60, `MOD_FOR (18) + MOD_INT (15) = 33` de base na fórmula unificada; calibrado com `MOD_Arma (15)` e habilidade ápice `+27` para atingir exatamente o teto marcial comum de `75`).*
> 
- **Habilidades de Classe (Aprovadas — Teto Comum Eldritch):**
    - **Lâmina Óssea Colossal** (`hab_lamina_ossea_colossal`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: `Ataque: +16`. Deforma o braço inteiro em uma lâmina serrilhada de osso demoníaco e matéria escura, partindo escudos pesados e blocos de rocha.
    - **Bastião de Quitina e Olhos** (`hab_bastiao_quitina_olhos`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +16`. Recobre o tronco e membros com uma armadura viva de placas negras e olhos abissais que preveem ângulos de ataque.
    - **Enxame de Tentáculos Abissais** (`hab_enxame_tentaculos_abissais`) — *Ativa (Metamorfose/Controle) | Desbloqueio: Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Alcance: Área curta ao redor | Duração: 1 turno*: `Ataque: +15` *(Área)*. Faz irromper dezenas de tentáculos cortantes pelo corpo que dilaceram e prendem todos os inimigos adjacentes até o próximo turno.
    - **Corpo Mutagênico Supremo** (`hab_corpo_mutagenico_supremo`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Defesa: +4` permanente, apresenta regeneração corporal visível ao ativar habilidades de metamorfose e permite sustentar alterações parciais (como garras ou olhos extras) com estabilidade corporal.
    - **Manifestação do Horror Primordial** (`hab_manifestacao_horror_primordial`) — *Ativa (Metamorfose) | Desbloqueio: Nv. 60 | Custo: 28 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: `Ataque: +27`. Assume momentaneamente uma silhueta monstruosa de múltiplos braços, mandíbulas e asas abissais (`18 MOD_FOR + 15 MOD_INT + 15 MOD_ARMA + 27 MOD_HABILIDADE = 75`, atingindo o teto marcial comum), obliterando o alvo e abrindo uma cratera profunda no solo.