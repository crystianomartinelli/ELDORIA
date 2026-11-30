# classes_arvore6_nobreza.md

**Versão:** 1.2
**Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`
**Status da Árvore:** Completa (Básica, Inicial, Intermediária e Avançada Aprovadas)

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 6 (Nobreza)**, exclusiva para filhos e descendentes de nobres. Abrange do Rank Básico (`Nobre`) até todas as ramificações do Rank Avançado (`Cavaleiro Real`, `Cavaleiro Guardião` e `Cavaleiro Implacável`).
> 

---

## 1. Nobre (`cls_nobre`) — *Raiz da Árvore 6*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Critério de Elegibilidade:** Exclusiva para filhos/descendentes de nobres (bloqueada para plebeus).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Herdeiro de linhagem aristocrática treinado desde cedo em etiqueta, esgrima básica, montaria e comando de vassalos dentro dos limites humanos. Evolui para `Escudeiro`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e médias (espadas curtas, espadas longas, floretes, lanças).
    - **Escudos:** Permitidos.
    - **Armaduras:** Armaduras leves e roupas nobres *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **12** | **5** | **10** | **0** | **5** | **0** |
| **20** | 2 | **16** | **5** | **10** | **10** | **5** | **0** |
| **30** | 4 | **24** | **8** | **20** | **10** | **15** | **0** |
| **40** | 6 | **32** | **12** | **20** | **20** | **15** | **10** |
| **50** | 9 | **44** | **18** | **30** | **20** | **25** | **20** |
| **60** | 12 | **56** | **24** | **40** | **30** | **35** | **20** |
- **Habilidades de Classe (Aprovadas — Limites Humanos):**
    - **Estocada Disciplinada** (`hab_estocada_disciplinada`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 2 Mana | Recarga: 1 turno | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +2**. Golpe técnico de esgrima nobre focado em postura e precisão.
    - **Ordem de Comando** (`hab_ordem_comando`) — *Ativa (Suporte) | Desbloqueio: Nv. 15 | Custo: 3 Mana | Recarga: 2 turnos | Alcance: Médio (1 aliado) | Duração: 1 turno*: Concede **Ataque: +2** no próximo ataque de um aliado escolhido que possa ouvir a instrução.
    - **Postura Aristocrática** (`hab_postura_aristocratica`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 4 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +2**. Mantém a guarda erguida com serenidade e controle de distância, desviando ataques frontais.
    - **Etiqueta e Liderança** (`hab_etiqueta_lideranca`) — *Passiva | Desbloqueio: Nv. 45 | Permanente (fora de combate)*: Concede autoridade social reconhecida em negociações formais, audiências e coordenação logística de subordinados ou tropas.
    - **Golpe Soberano de Linhagem** (`hab_golpe_soberano_linhagem`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 6 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +5**. Ataque decisivo de esgrima nobre que concentra firmeza e técnica refinada em um único corte.

---

## 2. Escudeiro (`cls_escudeiro`) — *Evolução Inicial da Árvore 6*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`20` no Nv. 0 até `110` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Evolução direta de `Nobre`. Combatente juramentado em treinamento marcial intensivo, apto a portar armaduras completas, escudos pesados e sustentar aliados em combate real. Evolui para `Cavaleiro`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **20** | **5** | **15** | **0** | **10** | **0** |
| **10** | 4 | **30** | **8** | **25** | **10** | **10** | **0** |
| **20** | 6 | **40** | **12** | **35** | **10** | **10** | **10** |
| **30** | 9 | **55** | **18** | **55** | **10** | **10** | **20** |
| **40** | 12 | **70** | **24** | **75** | **20** | **10** | **20** |
| **50** | 16 | **90** | **32** | **95** | **20** | **20** | **30** |
| **60** | 20 | **110** | **40** | **115** | **30** | **20** | **40** |
- **Habilidades de Classe (Aprovadas — Salto Qualitativo):**
    - **Investida de Escudeiro** (`hab_investida_escudeiro`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 5 Mana | Recarga: 2 turnos | Alcance: Avanço frontal (1 alvo)*: **Ataque: +7**. Avança com vigor sobrenatural usando o peso da lâmina ou escudo para quebrar formações e rachar estruturas de pedra comuns.
    - **Guarda Juramentada** (`hab_guarda_juramentada`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 6 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +6**. Assume postura inabalável com escudo ou arma, absorvendo impactos capazes de derrubar soldados comuns.
    - **Voz de Formação** (`hab_voz_formacao`) — *Ativa (Suporte) | Desbloqueio: Nv. 30 | Custo: 8 Mana | Recarga: 3 turnos | Alcance: Área média ao redor (Aliados) | Duração: 1 turno*: Concede **Defesa: +3** a todos os aliados próximos até o início do próximo turno.
    - **Disciplina de Juramento** (`hab_disciplina_juramento`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em **+1** o modificador de `Ataque` ou `Defesa` concedido por qualquer habilidade de suporte usada pelo personagem.
    - **Golpe de Vanguarda Nobre** (`hab_golpe_vanguarda_nobre`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 10 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +10**. Golpe descendente carregado de pressão marcial capaz de partir escudos comuns e abrir fendas no solo.

---

## 3. Cavaleiro (`cls_cavaleiro`) — *Evolução Intermediária da Árvore 6*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Evolução direta de `Escudeiro`. Guerreiro blindado de elite e líder de campo de batalha, combinando ofensiva pesada, proteção de linha e comandos táticos. Ramifica-se no Rank Avançado em `Cavaleiro Real`, `Cavaleiro Guardião` ou `Cavaleiro Implacável`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **25** | **10** | **10** | **10** |
| **10** | 8 | **50** | **16** | **40** | **10** | **15** | **20** |
| **20** | 12 | **70** | **24** | **60** | **20** | **20** | **25** |
| **30** | 16 | **90** | **32** | **85** | **20** | **25** | **35** |
| **40** | 21 | **115** | **42** | **110** | **30** | **30** | **45** |
| **50** | 26 | **140** | **52** | **140** | **30** | **35** | **60** |
| **60** | 32 | **170** | **64** | **170** | **40** | **40** | **75** |
- **Habilidades de Classe (Aprovadas):**
    - **Carga de Cavalaria** (`hab_carga_cavalaria`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Alcance: Avanço frontal (1 alvo)*: **Ataque: +12**. Avanço impetuoso (a pé ou montado) que atropela a guarda do oponente com impacto demolidor.
    - **Égide do Estandarte** (`hab_egide_estandarte`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 10 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +10**. Firma posição com aura marcial disciplinada, resistindo a investidas de monstros e projéteis pesados.
    - **Grito de Guerra Nobre** (`hab_grito_guerra_nobre`) — *Ativa (Suporte) | Desbloqueio: Nv. 30 | Custo: 13 Mana | Recarga: 3 turnos | Alcance: Área média ao redor (Aliados) | Duração: 2 turnos*: Concede **Ataque: +4** e **Defesa: +4** a todos os aliados na área.
    - **Presença Comandante** (`hab_presenca_comandante`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Sempre que houver pelo menos um aliado próximo em combate, o personagem recebe **Defesa: +3** permanente.
    - **Sentença da Lâmina Nobre** (`hab_sentenca_lamina_nobre`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +17**. Golpe preciso e devastador que rompe armaduras médias e abre cratera no ponto de impacto.

---

## 4. Cavaleiro Real (`cls_cavaleiro_real`) — *Evolução Avançada da Árvore 6 (Via Liderança e Comando)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Comandante supremo da guarda da coroa e estrategista de vanguarda, capaz de multiplicar a letalidade e a resistência de batalhões inteiros enquanto luta na linha de frente.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **50** | **10** | **20** | **25** |
| **10** | 15 | **85** | **30** | **75** | **20** | **25** | **35** |
| **20** | 21 | **115** | **42** | **105** | **20** | **35** | **55** |
| **30** | 27 | **145** | **54** | **135** | **30** | **45** | **65** |
| **40** | 34 | **180** | **68** | **170** | **40** | **55** | **80** |
| **50** | 42 | **220** | **84** | **210** | **40** | **70** | **105** |
| **60** | 50 | **260** | **100** | **250** | **50** | **80** | **125** |
- **Habilidades de Classe (Aprovadas):**
    - **Golpe da Coroa** (`hab_golpe_coroa`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +18**. Ataque marcial preciso que rompe a guarda do inimigo e inspira aliados próximos.
    - **Formação Real Impenetrável** (`hab_formacao_real_impenetravel`) — *Ativa (Suporte) | Desbloqueio: Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Alcance: Área ampla ao redor (Aliados) | Duração: 2 turnos*: Concede **Defesa: +9** ao usuário e a todos os aliados dentro da zona de comando.
    - **Ordem de Execução Suprema** (`hab_ordem_execucao_suprema`) — *Ativa (Suporte) | Desbloqueio: Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Alcance: Área ampla ao redor (Aliados) | Duração: 2 turnos*: Concede **Ataque: +8** a todos os aliados próximos.
    - **Soberania Tática** (`hab_soberania_tatica`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Mantém disciplina e precisão no uso de suas habilidades, sem alterar seus custos mecânicos.
    - **Julgamento do Estandarte Real** (`hab_julgamento_estandarte_real`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Alcance: Área frontal ampla*: **Ataque: +26** *(Área)*. Libera uma onda de pressão marcial com a arma que varre o campo à frente e abre caminho para o avanço das tropas.

---

## 5. Cavaleiro Guardião (`cls_cavaleiro_guardiao`) — *Evolução Avançada da Árvore 6 (Via Proteção e Bastião)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte (Híbrida — 2 especialidades).
- **Identidade:** Muralha viva da nobreza, especializado em defesa absoluta, absorção de impactos colossais e proteção direta de aliados vulneráveis.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **40** | **10** | **10** | **45** |
| **10** | 15 | **85** | **30** | **60** | **10** | **15** | **70** |
| **20** | 21 | **115** | **42** | **85** | **20** | **20** | **90** |
| **30** | 27 | **145** | **54** | **110** | **20** | **25** | **120** |
| **40** | 34 | **180** | **68** | **140** | **30** | **30** | **145** |
| **50** | 42 | **220** | **84** | **170** | **30** | **40** | **185** |
| **60** | 50 | **260** | **100** | **200** | **40** | **40** | **225** |
- **Habilidades de Classe (Aprovadas):**
    - **Impacto de Bastião** (`hab_impacto_bastiao`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +16**. Golpe pesado com escudo ou arma que repele o inimigo e estabiliza a linha de frente.
    - **Muralha Inexpugnável** (`hab_muralha_inexpugnavel`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +22**. Concentra vigor defensivo extremo no corpo e na armadura, bloqueando golpes de destruição estrutural.
    - **Égide Protetora de Grupo** (`hab_egide_protetora_grupo`) — *Ativa (Suporte) | Desbloqueio: Nv. 30 | Custo: 19 Mana | Recarga: 3 turnos | Alcance: Área média ao redor (Aliados) | Duração: 2 turnos*: Concede **Defesa: +11** a todos os aliados adjacentes ou próximos.
    - **Baluarte Vivo** (`hab_baluarte_vivo`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede **Defesa: +5** permanente ao personagem em qualquer situação de combate.
    - **Contra-Golpe do Bastião** (`hab_contra_golpe_bastiao`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 25 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +24**. Converte toda a massa e estabilidade defensiva em uma pancada frontal capaz de atordoar o alvo até o próximo turno.

---

## 6. Cavaleiro Implacável (`cls_cavaleiro_implacavel`) — *Evolução Avançada da Árvore 6 (Via Ofensiva Pesada)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Ponta de lança destrutiva da aristocracia guerreira, abrindo mão do suporte para concentrar potência ofensiva no teto marcial comum (`Ataque Total = 75`) e romper qualquer linha inimiga.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Leves, médias e pesadas.
    - **Escudos:** Permitidos.
    - **Armaduras:** Leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **75** | **15** | **0** | **15** |
| **10** | 15 | **85** | **30** | **105** | **25** | **0** | **25** |
| **20** | 21 | **115** | **42** | **140** | **30** | **0** | **45** |
| **30** | 27 | **145** | **54** | **180** | **40** | **0** | **55** |
| **40** | 34 | **180** | **68** | **220** | **50** | **0** | **75** |
| **50** | 42 | **220** | **84** | **260** | **60** | **0** | **105** |
| **60** | 50 | **260** | **100** | **300** | **70** | **0** | **135** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Lança Rompe-Fileiras** (`hab_lanca_rompe_fileiras`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 14 Mana | Recarga: 2 turnos | Alcance: Avanço frontal (1 alvo)*: **Ataque: +20**. Investida fulminante que atravessa bloqueios comuns e estilhaça escudos pesados.
    - **Couraça Inabalável** (`hab_couraca_inabalavel`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 16 Mana | Recarga: 3 turnos | Duração: 2 turnos*: **Defesa: +15**. Sustenta postura ofensiva blindada, absorvendo contra-ataques sem interromper o avanço.
    - **Varredura Devastadora Nobre** (`hab_varredura_devastadora_nobre`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 20 Mana | Recarga: 3 turnos | Alcance: Área frontal ampla*: **Ataque: +21** *(Área)*. Golpe circular de força colossal que varre todos os inimigos à frente.
    - **Ímpeto de Ruptura** (`hab_impeto_ruptura`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Todos os ataques realizados pelo personagem recebem `Ataque: +4` adicional.
    - **Aniquilação da Vanguarda** (`hab_aniquilacao_vanguarda`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 28 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo ou estrutura)*: **Ataque: +30**. Técnica suprema da cavalaria pesada (`30 MOD_FOR + 15 MOD_ARMA + 30 MOD_HABILIDADE = 75`, atingindo o teto marcial comum), abrindo crateras no terreno e demolindo fortificações.