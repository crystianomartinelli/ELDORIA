# classes_arvore5_criminosa.md

**Versão:** 1.2 | **Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`
**Status da Árvore:** Completa (Básica, Inicial, Intermediária e Avançada Aprovadas)

> **Nota:** Módulo exclusivo da **Árvore 5 (Criminosa)**, separada da vertente demoníaca (`classes_arvore7_demoniaca.md`). Abrange do Rank Básico (`Criminoso`) até todas as ramificações do Rank Avançado (`Algoz Fantasma`, `Mestre da Intriga`, `Colosso do Submundo` e `Lorde do Submundo`).
> 

---

## Mapa de Evolução da Árvore 5 (Criminosa)

- **Básica:** `Criminoso` (`cls_criminoso`)
- **Inicial:** `Ladrão` (`cls_ladrao`) | `Bandido` (`cls_bandido`)
- **Intermediária:**
    - *De Ladrão:* `Assassino` (`cls_assassino`) | `Vigarista` (`cls_vigarista`)
    - *De Bandido:* `Bandido Brutamontes` (`cls_bandido_brutamontes`) | `Chefe do Crime` (`cls_chefe_crime`)
- **Avançada (Teto Comum):**
    - *De Assassino:* `Algoz Fantasma` (`cls_algoz_fantasma`)
    - *De Vigarista:* `Mestre da Intriga` (`cls_mestre_intriga`)
    - *De Bandido Brutamontes:* `Colosso do Submundo` (`cls_colosso_submundo`)
    - *De Chefe do Crime:* `Lorde do Submundo` (`cls_lorde_submundo`)

---

## 1. Criminoso (`cls_criminoso`) — *Raiz da Árvore 5*

- **Rank:** Básico (`Nível 0` a `60` — orçamento `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Marginal oportunista das ruas, habituado a brigas desleais, emboscadas simples e fugas rápidas dentro dos limites humanos. Evolui para `Ladrão` ou `Bandido`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e médias; sem escudos; armaduras leves e roupas comuns.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **12** | **5** | **10** | **5** | **0** | **0** |
| **20** | 2 | **16** | **5** | **15** | **10** | **0** | **0** |
| **30** | 4 | **24** | **8** | **25** | **20** | **0** | **0** |
| **40** | 6 | **32** | **12** | **35** | **30** | **0** | **0** |
| **50** | 9 | **44** | **18** | **45** | **40** | **0** | **10** |
| **60** | 12 | **56** | **24** | **60** | **50** | **0** | **15** |
- **Habilidades de Classe (Aprovadas — Limites Humanos):**
    - **Golpe Sujo** (`hab_golpe_sujo`) — *Ativa | Nv. 1 | Custo: 2 Mana | Recarga: 1 turno | Corpo a corpo (1 alvo)*: **Ataque: +2**. Ataque baixo direcionado a articulações ou flancos expostos.
    - **Recuo Ágil** (`hab_recuo_agil`) — *Ativa | Nv. 15 | Custo: 3 Mana | Recarga: 2 turnos | Duração: 1 turno*: **Defesa: +2**. Afasta-se rapidamente aproveitando obstáculos do ambiente.
    - **Chute Desestabilizador** (`hab_chute_desestabilizador`) — *Ativa | Nv. 30 | Custo: 4 Mana | Recarga: 3 turnos | Corpo a corpo (1 alvo) | Duração: 1 turno*: **Ataque: +2**. Golpe nas pernas.
    - **Instinto de Beco** (`hab_instinto_beco`) — *Passiva | Nv. 45 | Permanente (fora de combate)*: Perícia para identificar rotas de fuga, avaliar alvos vulneráveis e ocultar pequenos objetos.
    - **Emboscada de Rua** (`hab_emboscada_rua`) — *Ativa | Nv. 60 | Custo: 6 Mana | Recarga: 3 turnos | Corpo a corpo (1 alvo)*: **Ataque: +5**. Ataque súbito desferido quando o alvo está distraído ou cercado.

---

## 2. Ladrão (`cls_ladrao`) — *Evolução Inicial (Via Furtividade e Agilidade)*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`16` no Nv. 0 até `88` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle (Híbrida — 2 especialidades).
- **Identidade:** Evolução ágil de `Criminoso`, especializado em invasões silenciosas, roubo rápido e ataques oportunistas. Evolui para `Assassino` ou `Vigarista`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e armas leves de arremesso; sem escudos; armaduras leves.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **16** | **5** | **10** | **15** | **0** | **0** |
| **10** | 4 | **24** | **8** | **15** | **30** | **0** | **0** |
| **20** | 6 | **32** | **12** | **20** | **45** | **0** | **0** |
| **30** | 9 | **44** | **18** | **30** | **60** | **0** | **5** |
| **40** | 12 | **56** | **24** | **40** | **75** | **0** | **10** |
| **50** | 16 | **72** | **32** | **55** | **95** | **0** | **15** |
| **60** | 20 | **88** | **40** | **65** | **115** | **0** | **25** |
- **Habilidades de Classe (Aprovadas — Salto Qualitativo):**
    - **Punhalada Precisa** (`hab_punhalada_precisa`) — *Ativa | Nv. 1 | Custo: 5 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +7**. Golpe veloz que atravessa frestas em couro endurecido ou malha leve.
    - **Sombra Urbana** (`hab_sombra_urbana`) — *Ativa | Nv. 15 | Custo: 6 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +6**. Desloca-se com passos inaudíveis, ocultando sua silhueta na penumbra ou multidões.
    - **Arremesso Imobilizador** (`hab_arremesso_imobilizador`) — *Ativa | Nv. 30 | Custo: 8 Mana | Recarga: 3 turnos | Curto a Médio (1 alvo) | Duração: 1 turno*: **Ataque: +6**. Lança projétil leve nos tendões do alvo, imobilizando-o até o próximo turno.
    - **Mestre de Gazua** (`hab_mestre_gazua`) — *Passiva | Nv. 45 | Permanente*: Abre fechaduras complexas, desarma armadilhas mecânicas e escala muros com agilidade sobre-humana; concede `Ataque: +2` contra alvos desprevenidos.
    - **Corte de Fuga** (`hab_corte_fuga`) — *Ativa | Nv. 60 | Custo: 11 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +10**. Corte profundo seguido de recuo acrobático, ganhando `Defesa: +3` até o próximo turno.

---

## 3. Bandido (`cls_bandido`) — *Evolução Inicial (Via Força e Intimidação)*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`20` no Nv. 0 até `110` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Evolução bruta de `Criminoso`, especializado em saques armados, força física esmagadora e pressão frontal. Evolui para `Bandido Brutamontes` ou `Chefe do Crime`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves, médias e pesadas; escudos permitidos; armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **20** | **5** | **15** | **5** | **0** | **5** |
| **10** | 4 | **30** | **8** | **25** | **10** | **0** | **10** |
| **20** | 6 | **40** | **12** | **40** | **10** | **0** | **15** |
| **30** | 9 | **55** | **18** | **55** | **20** | **0** | **20** |
| **40** | 12 | **70** | **24** | **75** | **20** | **0** | **30** |
| **50** | 16 | **90** | **32** | **100** | **30** | **0** | **35** |
| **60** | 20 | **110** | **40** | **120** | **40** | **0** | **45** |
- **Habilidades de Classe (Aprovadas — Salto Qualitativo):**
    - **Golpe Esmagador** (`hab_golpe_esmagador`) — *Ativa | Nv. 1 | Custo: 5 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo ou estrutura)*: **Ataque: +8**. Impacto brutal capaz de rachar escudos comuns e abrir fendas em pedra comum.
    - **Postura de Saqueador** (`hab_postura_saqueador`) — *Ativa | Nv. 15 | Custo: 6 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +6**. Fecha a guarda com peso corporal, absorvendo golpes diretos sem recuar.
    - **Varredura Brutal** (`hab_varredura_brutal`) — *Ativa | Nv. 30 | Custo: 8 Mana | Recarga: 3 turnos | Arco frontal curto (Área)*: **Ataque: +6** *(Área)*. Balança a arma em arco largo contra todos à frente.
    - **Crueldade Oportunista** (`hab_crueldade_oportunista`) — *Passiva | Nv. 45 | Permanente*: Concede `Ataque: +3` contra alvos com `PV` abaixo de `50%` ou imobilizados.
    - **Quebra-Crânio** (`hab_quebra_cranio`) — *Ativa | Nv. 60 | Custo: 11 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +10**. Golpe vertical que atordoa o alvo até o próximo turno.

---

## 4. Assassino (`cls_assassino`) — *Evolução Intermediária (De Ladrão — Via Execução)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Especialista em eliminações rápidas, golpes letais em pontos vitais e infiltração silenciosa. Evolui para `Algoz Fantasma`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e armas leves de arremesso; sem escudos; armaduras leves.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **15** | **35** | **0** | **5** |
| **10** | 8 | **40** | **16** | **25** | **55** | **0** | **5** |
| **20** | 12 | **56** | **24** | **40** | **75** | **0** | **10** |
| **30** | 16 | **72** | **32** | **55** | **95** | **0** | **15** |
| **40** | 21 | **92** | **42** | **70** | **125** | **0** | **20** |
| **50** | 26 | **112** | **52** | **90** | **150** | **0** | **25** |
| **60** | 32 | **136** | **64** | **110** | **180** | **0** | **35** |
- **Habilidades de Classe (Aprovadas):**
    - **Perfuração Cardíaca** (`hab_perfuracao_cardiaca`) — *Ativa | Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +13** (**Ataque: +16** se o alvo estiver desprevenido ou ainda não tiver agido).
    - **Passo Desvanecente** (`hab_passo_desvanecente`) — *Ativa | Nv. 15 | Custo: 9 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +11**. Desaparece da linha de visão imediata em explosão de velocidade.
    - **Rajada de Adagas** (`hab_rajada_adagas`) — *Ativa | Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Curto a Médio (Área frontal)*: **Ataque: +11** *(Área)*. Lança um leque de lâminas ocultas contra os inimigos à frente.
    - **Lâmina Silenciosa** (`hab_lamina_silenciosa`) — *Passiva | Nv. 45 | Permanente*: Ataques por trás ou a partir de furtividade recebem `Ataque: +3` adicional.
    - **Sentença Mortal** (`hab_sentenca_mortal`) — *Ativa | Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +18**. Sequência relâmpago de cortes em pontos vitais.

---

## 5. Vigarista (`cls_vigarista`) — *Evolução Intermediária (De Ladrão — Via Manipulação e Sabotagem)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Controle e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Mestre do engodo, fintas psicológicas, sabotagem de equipamentos e manipulação tática. Evolui para `Mestre da Intriga`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e armas leves de arremesso; sem escudos; armaduras leves e roupas comuns.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **10** | **30** | **10** | **5** |
| **10** | 8 | **40** | **16** | **15** | **45** | **15** | **10** |
| **20** | 12 | **56** | **24** | **25** | **65** | **20** | **15** |
| **30** | 16 | **72** | **32** | **35** | **85** | **25** | **20** |
| **40** | 21 | **92** | **42** | **45** | **110** | **35** | **25** |
| **50** | 26 | **112** | **52** | **55** | **135** | **45** | **30** |
| **60** | 32 | **136** | **64** | **70** | **160** | **55** | **40** |
- **Habilidades de Classe (Aprovadas):**
    - **Finta Desconcertante** (`hab_finta_desconcertante`) — *Ativa | Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo) | Duração: 1 turno*: **Ataque: +10**.
    - **Cortina de Fumaça** (`hab_cortina_fumaca`) — *Ativa | Nv. 15 | Custo: 10 Mana | Recarga: 3 turnos | Área curta ao redor | Duração: 1 turno*: Concede **Defesa: +9** ao Vigarista e aos aliados próximos.
    - **Sabotagem de Guarda** (`hab_sabotagem_guarda`) — *Ativa | Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Curto (1 alvo) | Duração: 1 turno*: **Ataque: +9**. Desorganiza a postura do alvo por meio de uma sequência de movimentos enganosos.
    - **Leitura de Blefe** (`hab_leitura_blefe`) — *Passiva | Nv. 45 | Permanente*: Concede `Defesa: +3` permanente e permite identificar intenções ocultas, mentiras comuns ou emboscadas.
    - **Armadilha Improvisada** (`hab_armadilha_improvisada`) — *Ativa | Nv. 60 | Custo: 16 Mana | Recarga: 4 turnos | Médio (Área pequena) | Duração: 1 turno*: **Ataque: +14** *(Área)*. Fere e imobiliza todos os inimigos na zona até o próximo turno.

---

## 6. Bandido Brutamontes (`cls_bandido_brutamontes`) — *Evolução Intermediária (De Bandido — Via Força Bruta)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Executor implacável focado em força física monstruosa, resistência brutal e demolição frontal. Evolui para `Colosso do Submundo`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves, médias e pesadas; escudos permitidos; armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **30** | **10** | **0** | **15** |
| **10** | 8 | **50** | **16** | **50** | **10** | **0** | **25** |
| **20** | 12 | **70** | **24** | **75** | **15** | **0** | **35** |
| **30** | 16 | **90** | **32** | **100** | **20** | **0** | **45** |
| **40** | 21 | **115** | **42** | **130** | **25** | **0** | **60** |
| **50** | 26 | **140** | **52** | **160** | **30** | **0** | **75** |
| **60** | 32 | **170** | **64** | **195** | **40** | **0** | **90** |
- **Habilidades de Classe (Aprovadas):**
    - **Arremesso Brutal** (`hab_arremesso_brutal`) — *Ativa | Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +13**. Golpeia ou arremessa o alvo com potência descomunal.
    - **Pele Calejada** (`hab_pele_calejada`) — *Ativa | Nv. 15 | Custo: 10 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +9**. Tensiona a musculatura pesada para suportar impactos diretos sem recuar.
    - **Pisada Demolidora** (`hab_pisada_demolidora`) — *Ativa | Nv. 30 | Custo: 13 Mana | Recarga: 3 turnos | Área curta ao redor*: **Ataque: +12** *(Área)*. Golpeia o solo, rachando pedras e derrubando oponentes próximos.
    - **Fúria Intimidadora** (`hab_furia_intimidadora`) — *Passiva | Nv. 45 | Permanente*: Concede `Ataque: +3` permanente contra alvos com `FOR` inferior.
    - **Esmagamento Total** (`hab_esmagamento_total`) — *Ativa | Nv. 60 | Custo: 18 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo ou estrutura)*: **Ataque: +18**. Impacto colossal capaz de pulverizar barreiras de pedra e partir escudos reforçados.

---

## 7. Chefe do Crime (`cls_chefe_crime`) — *Evolução Intermediária (De Bandido — Via Liderança e Comando)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Líder de gangues ou sindicatos locais que combina brutalidade marcial com ordens táticas para seus capangas. Evolui para `Lorde do Submundo`.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves, médias e pesadas; escudos permitidos; armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **25** | **15** | **0** | **15** |
| **10** | 8 | **50** | **16** | **40** | **20** | **0** | **25** |
| **20** | 12 | **70** | **24** | **60** | **30** | **0** | **35** |
| **30** | 16 | **90** | **32** | **80** | **40** | **0** | **45** |
| **40** | 21 | **115** | **42** | **105** | **50** | **0** | **60** |
| **50** | 26 | **140** | **52** | **130** | **65** | **0** | **70** |
| **60** | 32 | **170** | **64** | **160** | **80** | **0** | **85** |
- **Habilidades de Classe (Aprovadas):**
    - **Golpe de Execução** (`hab_golpe_execucao`) — *Ativa | Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +11** (**Ataque: +15** se o alvo já tiver sido atacado por um aliado na rodada).
    - **Guarda do Chefão** (`hab_guarda_chefao`) — *Ativa | Nv. 15 | Custo: 10 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +9** e concede `Defesa: +2` aos aliados próximos.
    - **Ordem de Cerco** (`hab_ordem_cerco`) — *Ativa | Nv. 30 | Custo: 13 Mana | Recarga: 3 turnos | Área média ao redor | Duração: 1 turno*: **Ataque: +10** e concede `Ataque: +4` aos aliados na zona até o fim da rodada.
    - **Autoridade Marginal** (`hab_autoridade_marginal`) — *Passiva | Nv. 45 | Permanente*: Concede `Ataque: +2` e `Defesa: +2` enquanto houver pelo menos um aliado em combate ao seu lado.
    - **Sentença do Sindicato** (`hab_sentenca_sindicato`) — *Ativa | Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +16**. Faz o próximo ataque de um aliado contra o mesmo alvo causar `Ataque: +5` adicional.

---

## 8. Algoz Fantasma (`cls_algoz_fantasma`) — *Evolução Avançada (Via Assassino)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Ápice dos assassinos do submundo, capaz de atravessar linhas de guarda sem rastros e abater alvos protegidos com precisão letal.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e armas leves de arremesso; sem escudos; armaduras leves.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **30** | **60** | **0** | **15** |
| **10** | 15 | **68** | **30** | **45** | **90** | **0** | **20** |
| **20** | 21 | **92** | **42** | **65** | **125** | **0** | **25** |
| **30** | 27 | **116** | **54** | **85** | **160** | **0** | **30** |
| **40** | 34 | **144** | **68** | **110** | **200** | **0** | **35** |
| **50** | 42 | **176** | **84** | **135** | **245** | **0** | **45** |
| **60** | 50 | **208** | **100** | **160** | **290** | **0** | **55** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Estocada do Carrasco** (`hab_estocada_carrasco`) — *Ativa | Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +19** (**Ataque: +24** se o alvo estiver desprevenido, flanqueado ou com `PV` abaixo de `50%`).
    - **Vulto Inalcançável** (`hab_vulto_inalcancavel`) — *Ativa | Nv. 15 | Custo: 15 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +16**. Desloca-se em velocidade imperceptível, apagando sua presença visual e sonora.
    - **Chuva de Lâminas Ocultas** (`hab_chuva_laminas_ocultas`) — *Ativa | Nv. 30 | Custo: 19 Mana | Recarga: 3 turnos | Área média frontal*: **Ataque: +18** *(Área)*. Dispara projéteis cortantes em leque de alta velocidade.
    - **Toque da Morte** (`hab_toque_morte`) — *Passiva | Nv. 45 | Permanente*: Ataques por trás ou furtivos recebem `Ataque: +5` adicional.
    - **Execução do Algoz** (`hab_execucao_algoz`) — *Ativa | Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +29**. Investida instantânea no ponto cego que perfura armaduras pesadas.

---

## 9. Mestre da Intriga (`cls_mestre_intriga`) — *Evolução Avançada (Via Vigarista)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Controle e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Manipulador supremo das sombras políticas e criminais, especialista em desarmar formações e anular defesas.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves e armas leves de arremesso; sem escudos; armaduras leves e roupas comuns.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **20** | **55** | **15** | **15** |
| **10** | 15 | **68** | **30** | **30** | **80** | **25** | **20** |
| **20** | 21 | **92** | **42** | **40** | **110** | **35** | **30** |
| **30** | 27 | **116** | **54** | **55** | **140** | **45** | **35** |
| **40** | 34 | **144** | **68** | **70** | **175** | **60** | **40** |
| **50** | 42 | **176** | **84** | **85** | **215** | **75** | **50** |
| **60** | 50 | **208** | **100** | **105** | **255** | **90** | **55** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Golpe de Engodo** (`hab_golpe_engodo`) — *Ativa | Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo) | Duração: 1 turno*: **Ataque: +17**. Executa uma finta calculada para abrir a guarda do alvo.
    - **Névoa do Ilusionista Urbano** (`hab_nevoa_ilusionista_urbano`) — *Ativa | Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Área média ao redor | Duração: 2 turnos*: Concede **Defesa: +14** ao usuário e aos aliados na área.
    - **Colapso Tático** (`hab_colapso_tatico`) — *Ativa | Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Médio (Área pequena) | Duração: 1 turno*: **Ataque: +16** *(Área)*. Imobiliza todos os alvos na zona até o próximo turno.
    - **Mente Inescrutável** (`hab_mente_inescrutavel`) — *Passiva | Nv. 45 | Permanente*: Concede `Defesa: +5` permanente.
    - **Xeque-Mate do Submundo** (`hab_xeque_mate_submundo`) — *Ativa | Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Curto a Médio (1 alvo)*: **Ataque: +24**. Encadeia uma sequência precisa que pressiona a guarda do alvo.

---

## 10. Colosso do Submundo (`cls_colosso_submundo`) — *Evolução Avançada (Via Bandido Brutamontes)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Força física absoluta das fileiras criminosas (`FOR 300` no Nv. 60), capaz de demolir muralhas e pulverizar escudos pesados.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves, médias e pesadas; escudos permitidos; armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **70** | **10** | **0** | **25** |
| **10** | 15 | **85** | **30** | **105** | **15** | **0** | **35** |
| **20** | 21 | **115** | **42** | **145** | **20** | **0** | **50** |
| **30** | 27 | **145** | **54** | **185** | **30** | **0** | **60** |
| **40** | 34 | **180** | **68** | **230** | **35** | **0** | **80** |
| **50** | 42 | **220** | **84** | **275** | **45** | **0** | **105** |
| **60** | 50 | **260** | **100** | **300** | **65** | **0** | **140** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Impacto Cataclísmico** (`hab_impacto_cataclismico`) — *Ativa | Nv. 1 | Custo: 14 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo ou estrutura)*: **Ataque: +20**. Estilhaça fortificações de pedra e abre brechas em formações blindadas.
    - **Muralha de Carne e Ferro** (`hab_muralha_carne_ferro`) — *Ativa | Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +15**. Suporta impactos de cerco sem recuar.
    - **Terremoto do Executor** (`hab_terremoto_executor`) — *Ativa | Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Área ampla ao redor*: **Ataque: +19** *(Área)*. Abre fissuras no solo e arremessa inimigos próximos.
    - **Brutalidade Imparável** (`hab_brutalidade_imparavel`) — *Passiva | Nv. 45 | Permanente*: Concede `Ataque: +4` contra alvos com `FOR` inferior.
    - **Ruína de Titã** (`hab_ruina_tita`) — *Ativa | Nv. 60 | Custo: 28 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo ou estrutura)*: **Ataque: +30**. Golpe ápice da brutalidade física comum (`30 MOD_FOR + 15 MOD_ARMA + 30 MOD_HABILIDADE = 75`), capaz de derrubar uma torre de vigia com um único impacto.

---

## 11. Lorde do Submundo (`cls_lorde_submundo`) — *Evolução Avançada (Via Chefe do Crime)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Soberano absoluto de impérios criminosos, unindo poder marcial temível a comandos que fortalecem aliados em larga escala.
- **Equipamentos Permitidos (NPCs/Inimigos):** Armas leves, médias e pesadas; escudos permitidos; armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **50** | **25** | **0** | **30** |
| **10** | 15 | **85** | **30** | **75** | **40** | **0** | **40** |
| **20** | 21 | **115** | **42** | **105** | **55** | **0** | **55** |
| **30** | 27 | **145** | **54** | **135** | **70** | **0** | **70** |
| **40** | 34 | **180** | **68** | **170** | **90** | **0** | **85** |
| **50** | 42 | **220** | **84** | **210** | **110** | **0** | **105** |
| **60** | 50 | **260** | **100** | **250** | **135** | **0** | **120** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Golpe do Soberano Oculto** (`hab_golpe_soberano_oculto`) — *Ativa | Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Corpo a corpo (1 alvo)*: **Ataque: +18** (**Ataque: +23** se o alvo já tiver sofrido dano de um aliado na rodada).
    - **Égide do Império Clandestino** (`hab_egide_imperio_clandestino`) — *Ativa | Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +13** e concede `Defesa: +5` aos aliados próximos.
    - **Decreto de Massacre** (`hab_decreto_massacre`) — *Ativa | Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Área ampla ao redor | Duração: 1 turno*: **Ataque: +16** e concede `Ataque: +7` aos aliados na zona até o fim da rodada.
    - **Domínio do Submundo** (`hab_dominio_submundo`) — *Passiva | Nv. 45 | Permanente*: Concede `Ataque: +4` e `Defesa: +4` enquanto houver aliados ao seu lado, além de `Ataque: +2` passivo aos subordinados próximos.
    - **Veredito do Lorde** (`hab_veredito_lorde`) — *Ativa | Nv. 60 | Custo: 27 Mana | Recarga: 4 turnos | Corpo a corpo (1 alvo)*: **Ataque: +26**. Faz todos os aliados causarem `Ataque: +8` adicional contra o alvo até o fim da rodada.