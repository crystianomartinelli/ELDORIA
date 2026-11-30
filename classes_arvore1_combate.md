# classes_arvore1_combate.md

**Versão:** 2.11 | **Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 1 (Combate Físico)**, abrangendo do Rank Básico (`Aprendiz de Combatente`) até todas as ramificações do Rank Avançado (`Implacável`, `Mercenário Veterano`, `Spartacus` e `Atirador de Elite`).
> 

---

## 1. Aprendiz de Combatente (`cls_aprendiz_combatente`) — *Raiz da Árvore 1*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`10` no Nv. 0 até `70` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Base marcial generalista de combate corpo a corpo para iniciantes da Árvore 1, evoluindo para `Combatente` no Rank Inicial.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **10** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **15** | **5** | **15** | **0** | **0** | **0** |
| **20** | 2 | **20** | **5** | **15** | **0** | **0** | **10** |
| **30** | 4 | **30** | **8** | **25** | **10** | **0** | **10** |
| **40** | 6 | **40** | **12** | **35** | **10** | **0** | **20** |
| **50** | 9 | **55** | **18** | **55** | **20** | **0** | **20** |
| **60** | 12 | **70** | **24** | **65** | **30** | **0** | **30** |
- **Habilidades de Classe (Aprovadas — Limites Humanos):**
    - **Golpe Firme** (`hab_golpe_firme`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 2 Mana | Recarga: 1 turno | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +2`. Desfere um ataque direto apoiado na base corporal, convertendo impulso em impacto concentrado.
    - **Postura de Guarda** (`hab_postura_guarda`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 3 Mana | Recarga: 2 turnos | Duração: 1 turno*: `Defesa: +2`. Assume uma base defensiva fechada, desviando golpes frontais com a arma ou escudo empunhado.
    - **Investida Curta** (`hab_investida_curta`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 4 Mana | Recarga: 3 turnos | Alcance: Curto avanço frontal (1 alvo)*: `Ataque: +3`. Avança rapidamente em linha reta para encurtar distância e golpear com o embalo da corrida.
    - **Respiração de Combate** (`hab_respiracao_combate`) — *Passiva | Desbloqueio: Nv. 45 | Permanente (fora de combate)*: A respiração controlada permite recuperar o fôlego com rapidez após esforços intensos, mantendo a postura e a concentração do combatente.
    - **Corte Decisivo** (`hab_corte_decisivo`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 6 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +5`. Técnica ápice de iniciante que concentra toda a força do tronco em um único golpe preciso na abertura do oponente.

---

## 2. Combatente (`cls_combatente`) — *Evolução Inicial da Árvore 1*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`, na proporção `1 MOD = 10 pontos de atributo`).
- **Perfil de `PV-Base`:** **Robusto** (`20` no Nv. 0 até `110` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Evolução direta de `Aprendiz de Combatente`. Classe versátil de combate físico corpo a corpo que adapta seu estilo conforme o armamento empunhado, buscando equilíbrio entre capacidade ofensiva e defensiva.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **20** | **5** | **15** | **10** | **0** | **0** |
| **10** | 4 | **30** | **8** | **25** | **10** | **0** | **10** |
| **20** | 6 | **40** | **12** | **35** | **20** | **0** | **10** |
| **30** | 9 | **55** | **18** | **55** | **20** | **0** | **20** |
| **40** | 12 | **70** | **24** | **75** | **30** | **0** | **20** |
| **50** | 16 | **90** | **32** | **95** | **40** | **0** | **30** |
| **60** | 20 | **110** | **40** | **115** | **50** | **0** | **40** |
- **Habilidades de Classe (Aprovadas — Salto Qualitativo):**
    - **Impacto Ruptor** (`hab_impacto_ruptor`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 4 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: `Ataque: +7`. Canaliza vigor marcial na lâmina ou impacto, capaz de estilhaçar escudos comuns e abrir rachaduras profundas em rocha sólida ou paredes de pedra.
    - **Muralha de Aço** (`hab_muralha_aco`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 5 Mana | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +5`. Firma os pés no solo com pressão sobrenatural, permitindo aparar ou bloquear impactos capazes de derrubar um homem comum sem recuar.
    - **Varredura Crescente** (`hab_varredura_crescente`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 7 Mana | Recarga: 3 turnos | Alcance: Arco frontal corpo a corpo (Área)*: `Ataque: +6` (Área). Executa um giro amplo que projeta uma onda de pressão curta pela lâmina, atingindo todos os inimigos à frente.
    - **Instinto Marcial** (`hab_instinto_marcial`) — *Passiva | Desbloqueio: Nv. 45 | Permanente (em combate)*: Ao iniciar um combate ou trocar de oponente, o primeiro ataque básico do usuário recebe `Ataque: +3` devido à leitura imediata de distância e abertura.
    - **Golpe Estilhaçador** (`hab_golpe_estilhacador`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 10 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +10`. Golpe vertical devastador que libera uma onda de choque no ponto de impacto, pulverizando rochas médias e abrindo brechas estruturais em construções resistentes.

---

## 3. Guerreiro (`cls_guerreiro`) — *Evolução Intermediária da Árvore 1 (Via Combate Pesado)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Especialista em linha de frente, resistência física e combate direto contra monstros e inimigos pesados; evolui para `Implacável`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **30** | **10** | **0** | **10** |
| **10** | 8 | **50** | **16** | **50** | **10** | **0** | **20** |
| **20** | 12 | **70** | **24** | **70** | **20** | **0** | **30** |
| **30** | 16 | **90** | **32** | **90** | **30** | **0** | **40** |
| **40** | 21 | **115** | **42** | **120** | **30** | **0** | **60** |
| **50** | 26 | **140** | **52** | **150** | **40** | **0** | **70** |
| **60** | 32 | **170** | **64** | **180** | **50** | **0** | **90** |
- **Habilidades de Classe (Aprovadas):**
    - **Golpe Sísmico** (`hab_golpe_sismico`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 8 Mana | Recarga: 3 turnos | Alcance: Área curta frontal*: `Ataque: +11` (Área). Golpeia o solo ou o alvo com força brutal, abalando o terreno e atingindo inimigos próximos.
    - **Bastião Inabalável** (`hab_bastiao_inabalavel`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 10 Mana | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +9`. Concentra vigor defensivo no corpo e no escudo/arma, resistindo a investidas de criaturas de grande porte.
    - **Quebra-Carapaça** (`hab_quebra_carapaca`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +14`. Ataque perfurante ou esmagador projetado para romper couraças grossas e defesas elevadas.
    - **Vigor de Vanguarda** (`hab_vigor_vanguarda`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Quando o `PV` atual estiver abaixo de `50%` do máximo, o Guerreiro recebe um buff automático de `Defesa: +4` enquanto durar o combate.
    - **Fúria da Terra** (`hab_furia_terra`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 18 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +18`. Libera toda a potência muscular em um golpe capaz de abrir crateras médias e derrubar criaturas gigantescas.

---

## 4. Mercenário (`cls_mercenario`) — *Evolução Intermediária da Árvore 1 (Via Grupo e Tática)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Combatente versátil e pragmático, focado em mobilidade, leitura tática e combate coordenado em grupo; evolui para `Mercenário Veterano`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **20** | **20** | **0** | **10** |
| **10** | 8 | **50** | **16** | **30** | **30** | **0** | **20** |
| **20** | 12 | **70** | **24** | **50** | **40** | **0** | **30** |
| **30** | 16 | **90** | **32** | **70** | **50** | **0** | **40** |
| **40** | 21 | **115** | **42** | **90** | **70** | **0** | **50** |
| **50** | 26 | **140** | **52** | **110** | **90** | **0** | **60** |
| **60** | 32 | **170** | **64** | **140** | **110** | **0** | **70** |
- **Habilidades de Classe (Aprovadas):**
    - **Corte Oportunista** (`hab_corte_oportunista`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 7 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +10`. Se o alvo já tiver sido atacado por um aliado nesta rodada, o modificador sobe para `Ataque: +14`.
    - **Passo Tático** (`hab_passo_tatico`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 8 Mana | Recarga: 3 turnos | Duração: Instantânea*: Desloca-se com explosão de velocidade para flanquear um inimigo ou reposicionar-se junto a um aliado sem expor a guarda, concedendo `Defesa: +5` até o próximo turno.
    - **Flanqueio Coordenado** (`hab_flanqueio_coordenado`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +13`. Golpe preciso que expõe a guarda do inimigo, concedendo `Ataque: +3` ao próximo aliado que atacar o mesmo alvo neste turno.
    - **Olho de Veterano** (`hab_olho_veterano`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +2` permanente contra alvos que estejam engajados em combate corpo a corpo com pelo menos um aliado.
    - **Execução de Contrato** (`hab_execucao_contrato`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 16 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +17`. Sequência rápida de dois golpes letais concentrados em pontos vitais.

---

## 5. Gladiador (`cls_gladiador`) — *Evolução Intermediária da Árvore 1 (Via Duelos e Arena)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Duelista de arena especializado em combate contra humanoides, controle de ritmo, contra-ataques e pressão agressiva; evolui para `Spartacus`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **20** | **20** | **0** | **10** |
| **10** | 8 | **50** | **16** | **40** | **30** | **0** | **10** |
| **20** | 12 | **70** | **24** | **60** | **40** | **0** | **20** |
| **30** | 16 | **90** | **32** | **80** | **60** | **0** | **20** |
| **40** | 21 | **115** | **42** | **100** | **80** | **0** | **30** |
| **50** | 26 | **140** | **52** | **130** | **90** | **0** | **40** |
| **60** | 32 | **170** | **64** | **160** | **110** | **0** | **50** |
- **Habilidades de Classe (Aprovadas):**
    - **Estocada de Arena** (`hab_estocada_arena`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 7 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +12`. Golpe veloz que rompe a postura de duelistas e humanoides armados.
    - **Aparar e Punir** (`hab_aparar_punir`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 9 Mana | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +7`. Ao bloquear ou aparar um ataque corpo a corpo enquanto este efeito estiver ativo, o Gladiador ganha `Ataque: +4` em seu próximo ataque.
    - **Golpe Desarmador** (`hab_golpe_desarmador`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 11 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo humanoide)*: `Ataque: +13`. Atinge o punho ou a arma do adversário com choque intenso, forçando-o a recuar ou desequilibrar sua guarda.
    - **Ritmo de Combate** (`hab_ritmo_combate`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: A cada ataque bem-sucedido contra o mesmo oponente em turnos consecutivos, o Gladiador acumula `Ataque: +2`, até o limite de `+6` (reinicia se trocar de alvo ou ficar um turno sem atacar).
    - **Investida do Campeão** (`hab_investida_campeao`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 16 Mana | Recarga: 4 turnos | Alcance: Avanço frontal (1 alvo)*: `Ataque: +18`. Avanço explosivo que culmina em um golpe demolidor capaz de partir escudos comuns ao meio.

---

## 6. Arqueiro (`cls_arqueiro`) — *Evolução Intermediária da Árvore 1 (Via Distância)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Especialista em combate à distância, precisão de longo alcance, mobilidade e disparos perfurantes; evolui para `Atirador de Elite`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Arcos e bestas (longo alcance) e armas leves para defesa pessoal.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **10** | **30** | **0** | **10** |
| **10** | 8 | **40** | **16** | **20** | **50** | **0** | **10** |
| **20** | 12 | **56** | **24** | **30** | **70** | **0** | **20** |
| **30** | 16 | **72** | **32** | **40** | **100** | **0** | **20** |
| **40** | 21 | **92** | **42** | **60** | **120** | **0** | **30** |
| **50** | 26 | **112** | **52** | **70** | **150** | **0** | **40** |
| **60** | 32 | **136** | **64** | **90** | **190** | **0** | **40** |
- **Habilidades de Classe (Aprovadas):**
    - **Disparo Perfurante** (`hab_disparo_perfurante`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 7 Mana | Recarga: 2 turnos | Alcance: Longo alcance (1 alvo)*: `Ataque: +12`. Flecha infundida com tensão marcial que rompe o ar com impacto suficiente para atravessar escudos de madeira e rachar placas de pedra.
    - **Salto de Recuo** (`hab_salto_recuo`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 8 Mana | Recarga: 3 turnos | Alcance: Pessoal / 1 alvo*: `Ataque: +8`. Dispara uma flecha rápida à queima-roupa enquanto salta para trás, criando distância segura do oponente.
    - **Chuva de Flechas** (`hab_chuva_flechas`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 13 Mana | Recarga: 3 turnos | Alcance: Longo alcance (Área)*: `Ataque: +11` (Área). Dispara uma saraivada para o alto que cai sobre uma zona ampla, atingindo todos os inimigos na área.
    - **Visão de Falcão** (`hab_visao_falcao`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Amplia drasticamente o alcance visual e de disparo efetivo do Arqueiro, concedendo `Ataque: +3` em disparos realizados a longa distância.
    - **Flecha Meteoro** (`hab_flecha_meteoro`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Alcance: Longo alcance (1 alvo)*: `Ataque: +18`. Tenciona o arco ao limite absoluto e dispara um projétil supersônico capaz de perfurar múltiplas barreiras e devastar o alvo principal.

---

## 7. Implacável (`cls_implacavel`) — *Evolução Avançada da Árvore 1 (Via Guerreiro)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Ápice comum da linha de vanguarda pesada da Árvore 1 (evolução de `Guerreiro`), focada em potência ofensiva bruta (`MOD_FOR` máximo de `30` no Nível 60) e resistência frontal.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **80** | **20** | **0** | **40** |
| **10** | 15 | **85** | **30** | **110** | **30** | **0** | **50** |
| **20** | 21 | **115** | **42** | **140** | **40** | **0** | **70** |
| **30** | 27 | **145** | **54** | **180** | **50** | **0** | **80** |
| **40** | 34 | **180** | **68** | **220** | **60** | **0** | **100** |
| **50** | 42 | **220** | **84** | **260** | **70** | **0** | **130** |
| **60** | 50 | **260** | **100** | **300** | **90** | **0** | **150** |
- **Habilidades de Classe (Aprovadas):**
    - **Onda Devastadora** (`hab_onda_devastadora`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 14 Mana | Recarga: 3 turnos | Alcance: Área frontal ampla*: `Ataque: +18` (Área). Desfere um impacto colossal que rasga o terreno à frente em linha e arremessa inimigos próximos.
    - **Corpo de Ferro Inabalável** (`hab_corpo_ferro_inabalavel`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: `Defesa: +15`. Enrijece a musculatura e a postura de guarda, absorvendo golpes capazes de demolir fortificações leves sem perder terreno.
    - **Esmagar Fortificação** (`hab_esmagar_fortificacao`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: `Ataque: +23`. Concentra o peso corporal e a potência dos braços para partir escudos pesados, carapaças de monstros de elite ou muralhas de pedra.
    - **Determinação Implacável** (`hab_determinacao_implacavel`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Ignora penalidades narrativas de dor ou exaustão em combate; enquanto o `PV` atual estiver abaixo de `50%`, concede `Ataque: +4` e `Defesa: +5`.
    - **Colapso Titânico** (`hab_colapso_titanico`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 28 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: `Ataque: +30`. Golpe ápice da vanguarda pesada, capaz de abrir uma cratera profunda no solo ou derrubar a base de uma torre de vigia com um único impacto.

---

## 8. Mercenário Veterano (`cls_mercenario_veterano`) — *Evolução Avançada da Árvore 1 (Via Mercenário)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Mestre tático e comandante de linha, especialista em explorar aberturas, coordenar aliados e neutralizar alvos prioritários.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **50** | **50** | **0** | **40** |
| **10** | 15 | **85** | **30** | **70** | **70** | **0** | **50** |
| **20** | 21 | **115** | **42** | **100** | **90** | **0** | **60** |
| **30** | 27 | **145** | **54** | **130** | **110** | **0** | **70** |
| **40** | 34 | **180** | **68** | **160** | **140** | **0** | **80** |
| **50** | 42 | **220** | **84** | **190** | **170** | **0** | **100** |
| **60** | 50 | **260** | **100** | **230** | **190** | **0** | **120** |
- **Habilidades de Classe (Aprovadas):**
    - **Golpe de Abertura** (`hab_golpe_abertura`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +17`. Sobe para `Ataque: +22` se o alvo já tiver sofrido ataque de um aliado na rodada.
    - **Evasão Tática** (`hab_evasao_tatica`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 14 Mana | Recarga: 3 turnos | Duração: 1 turno*: Reposiciona-se instantaneamente no campo de batalha sem quebrar a guarda, concedendo `Defesa: +11` até o próximo turno.
    - **Marca do Alvo Prioritário** (`hab_marca_alvo_prioritario`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 18 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +20`. Expõe uma falha crítica na defesa do inimigo, concedendo `Ataque: +5` a todos os aliados que atacarem o mesmo alvo até o fim da rodada.
    - **Sexto Sentido de Campanha** (`hab_sexto_sentido_campanha`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +4` permanente contra alvos flanqueados ou engajados com aliados.
    - **Sentença do Veterano** (`hab_sentenca_veterano`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +28`. Sequência fulminante de três cortes cirúrgicos em pontos vitais.

---

## 9. Spartacus (`cls_spartacus`) — *Evolução Avançada da Árvore 1 (Via Gladiador)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Lenda das arenas e duelista supremo, especializado em combate singular, contra-ataques letais e domínio absoluto sobre oponentes armados.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **60** | **50** | **0** | **30** |
| **10** | 15 | **85** | **30** | **80** | **70** | **0** | **40** |
| **20** | 21 | **115** | **42** | **110** | **90** | **0** | **50** |
| **30** | 27 | **145** | **54** | **140** | **110** | **0** | **60** |
| **40** | 34 | **180** | **68** | **170** | **140** | **0** | **70** |
| **50** | 42 | **220** | **84** | **210** | **170** | **0** | **80** |
| **60** | 50 | **260** | **100** | **250** | **200** | **0** | **90** |
- **Habilidades de Classe (Aprovadas):**
    - **Perfuração de Guarda** (`hab_perfuracao_guarda`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +18`. Golpe de precisão extrema que atravessa brechas entre placas de armadura e escudos.
    - **Contra-Ataque Soberano** (`hab_contra_ataque_soberano`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 15 Mana | Recarga: 3 turnos | Duração: 1 turno*: `Defesa: +12`. Ao aparar, bloquear ou esquivar de um ataque corpo a corpo enquanto ativo, ganha `Ataque: +7` no próximo golpe.
    - **Quebra-Lâmina** (`hab_quebra_lamina`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 18 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo humanoide)*: `Ataque: +21`. Impacto violento direcionado à arma ou escudo do adversário, podendo rachar equipamentos comuns ou abrir totalmente sua defesa.
    - **Domínio de Arena** (`hab_dominio_arena`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Em duelos (`1 contra 1`) ou contra o mesmo oponente em turnos seguidos, acumula `Ataque: +3` por turno consecutivo, até o limite de `+9`.
    - **Glória do Invicto** (`hab_gloria_invicto`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Alcance: Avanço frontal (1 alvo)*: `Ataque: +29`. Investida veloz culminando em um corte ou estocada demolidora capaz de partir escudos reforçados e abrir fendas profundas no solo.

---

## 10. Atirador de Elite (`cls_atirador_elite`) — *Evolução Avançada da Árvore 1 (Via Arqueiro)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Ápice do combate à distância, capaz de abater alvos a quilômetros de distância com precisão cirúrgica e perfuração extrema.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Arcos e bestas (longo alcance) e armas leves para defesa pessoal.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **30** | **80** | **0** | **30** |
| **10** | 15 | **68** | **30** | **40** | **110** | **0** | **40** |
| **20** | 21 | **92** | **42** | **50** | **150** | **0** | **50** |
| **30** | 27 | **116** | **54** | **70** | **190** | **0** | **50** |
| **40** | 34 | **144** | **68** | **90** | **230** | **0** | **60** |
| **50** | 42 | **176** | **84** | **110** | **280** | **0** | **70** |
| **60** | 50 | **208** | **100** | **130** | **330** | **0** | **80** |
- **Habilidades de Classe (Aprovadas):**
    - **Tiro Perfurante de Cerco** (`hab_tiro_perfurante_cerco`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Longo alcance (1 alvo)*: `Ataque: +19`. Projétil impulsionado por pressão marcial capaz de atravessar escudos pesados e estilhaçar rochas densas.
    - **Passo do Vento** (`hab_passo_vento`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 14 Mana | Recarga: 3 turnos | Alcance: Pessoal / 1 alvo*: `Ataque: +14`. Dispara um tiro rápido enquanto recua em salto acrobático, ganhando `Defesa: +9` até o próximo turno.
    - **Tempestade de Aço** (`hab_tempestade_aco`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 19 Mana | Recarga: 3 turnos | Alcance: Longo alcance (Área)*: `Ataque: +18` (Área). Dispara uma chuva densa de projéteis de alta velocidade sobre uma zona ampla.
    - **Olho Soberano** (`hab_olho_soberano`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +5` em ataques à distância e permite disparar sem penalidade visual contra alvos parcialmente cobertos ou em movimento rápido.
    - **Disparo Estrela Cadente** (`hab_disparo_estrela_cadente`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 27 Mana | Recarga: 4 turnos | Alcance: Longo alcance (1 alvo)*: `Ataque: +30`. Disparo supremo que rompe a barreira do som com rastro luminoso, perfurando fortificações e pulverizando o ponto de impacto.