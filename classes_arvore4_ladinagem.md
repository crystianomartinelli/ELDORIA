# classes_arvore4_ladinagem.md

**Versão:** 1.4 | **Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 4 (Ladinagem)**, abrangendo do Rank Básico (`Trapaceiro`) até todas as ramificações do Rank Avançado (`Duelista` e `Mestre das Sombras`). Todas as classes desta árvore utilizam o perfil **Equilibrado** de `PV-Base` e operam com foco primário em `AGI` e secundário em `FOR`.
> 

---

## 1. Trapaceiro (`cls_trapaceiro`) — *Raiz da Árvore 4*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle (Híbrida — 2 especialidades).
- **Identidade:** Sobrevivente ágil das ruas e becos, especializado em fugas rápidas, distrações, arrombamentos simples e ataques oportunistas dentro dos limites humanos. Evolui para `Ladino`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas) e armas leves de arremesso.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves e roupas comuns *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **5** | **0** | **0** |
| **10** | 1 | **12** | **5** | **0** | **15** | **0** | **0** |
| **20** | 2 | **16** | **5** | **10** | **15** | **0** | **0** |
| **30** | 4 | **24** | **8** | **10** | **35** | **0** | **0** |
| **40** | 6 | **32** | **12** | **20** | **45** | **0** | **0** |
| **50** | 9 | **44** | **18** | **25** | **60** | **0** | **10** |
| **60** | 12 | **56** | **24** | **35** | **70** | **0** | **20** |
- **Habilidades de Classe (Aprovadas — Limites Humanos):**
    - **Estocada Oportunista** (`hab_estocada_oportunista`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 2 Mana | Recarga: 1 turno | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +2**. Golpe rápido direcionado a brechas na guarda quando o oponente está distraído ou desequilibrado.
    - **Passo Evasivo** (`hab_passo_evasivo`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 3 Mana | Recarga: 2 turnos | Duração: 1 turno*: **Defesa: +2**. Deslocamento lateral curto que dificulta golpes frontais e facilita o recuo sem expor as costas.
    - **Arremesso Cegante** (`hab_arremesso_cegante`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 4 Mana | Recarga: 3 turnos | Alcance: Curto (1 alvo) | Duração: 1 turno*: **Ataque: +1**. Lança poeira, areia ou pequenos objetos nos olhos do alvo, criando uma abertura para o próximo golpe.
    - **Mãos Leves** (`hab_maos_leves`) — *Passiva | Desbloqueio: Nv. 45 | Permanente (fora de combate)*: Concede perícia prática para abrir fechaduras comuns, desarmar armadilhas mecânicas simples e ocultar pequenos objetos junto ao corpo sem chamar atenção.
    - **Corte Traiçoeiro** (`hab_corte_traicoeiro`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 6 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +5**. Ataque preciso na articulação ou flanco desprotegido do adversário ao aproveitar uma abertura súbita.

---

## 2. Ladino (`cls_ladino`) — *Evolução Inicial da Árvore 4*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`16` no Nv. 0 até `88` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle (Híbrida — 2 especialidades).
- **Identidade:** Evolução direta de `Trapaceiro`. Especialista em infiltração silenciosa, movimentação sobrenaturalmente ágil e ataques cirúrgicos em pontos vitais. Ramifica-se em `Dançarino das Lâminas` ou `Dançarino das Sombras`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, armas emparelhadas) e armas leves de arremesso.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **16** | **5** | **10** | **15** | **0** | **0** |
| **10** | 4 | **24** | **8** | **15** | **30** | **0** | **0** |
| **20** | 6 | **32** | **12** | **20** | **45** | **0** | **0** |
| **30** | 9 | **44** | **18** | **30** | **55** | **0** | **10** |
| **40** | 12 | **56** | **24** | **40** | **75** | **0** | **10** |
| **50** | 16 | **72** | **32** | **50** | **95** | **0** | **20** |
| **60** | 20 | **88** | **40** | **65** | **110** | **0** | **30** |
- **Habilidades de Classe (Aprovadas — Salto Qualitativo):**
    - **Perfuração Vital** (`hab_perfuracao_vital`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 5 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +7**. Golpe de precisão sobrenatural que encontra frestas em couro endurecido ou malha leve, atingindo pontos críticos.
    - **Vulto Silencioso** (`hab_vulto_silencioso`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 6 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +5**. Suprime o som dos passos e borra a silhueta em movimento rápido, permitindo reposicionar-se sem ser detectado facilmente.
    - **Corte Duplo Veloz** (`hab_corte_duplo_veloz`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 8 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +8**. Desfere dois cortes cruzados em fração de segundo.
    - **Passo Fantasma** (`hab_passo_fantasma`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Elimina ruídos de deslocamento em superfícies comuns e concede `Ataque: +3` no primeiro ataque realizado a partir de ocultação ou emboscada.
    - **Golpe de Nuca** (`hab_golpe_nuca`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 11 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +10**. Investida curta pelas costas ou flanco cego que atinge a base do crânio ou tendões, atordoando o alvo até o próximo turno.

---

## 3. Dançarino das Lâminas (`cls_dancarino_laminas`) — *Evolução Intermediária da Árvore 4 (Via Combate Ágil)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Combatente acrobático de combate aberto, especialista em empunhadura dupla, sequência contínua de cortes e aparadas ágeis em alta velocidade. Evolui para `Duelista`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, armas emparelhadas).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **20** | **30** | **0** | **0** |
| **10** | 8 | **40** | **16** | **30** | **50** | **0** | **0** |
| **20** | 12 | **56** | **24** | **40** | **70** | **0** | **10** |
| **30** | 16 | **72** | **32** | **60** | **90** | **0** | **10** |
| **40** | 21 | **92** | **42** | **80** | **110** | **0** | **20** |
| **50** | 26 | **112** | **52** | **100** | **140** | **0** | **20** |
| **60** | 32 | **136** | **64** | **120** | **170** | **0** | **30** |
- **Habilidades de Classe (Aprovadas):**
    - **Dança das Lâminas Gêmeas** (`hab_danca_laminas_gemeas`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +12**. Executa uma combinação fluida de três cortes em sequência.
    - **Giro Defletor** (`hab_giro_defletor`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 9 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +8**. Mantém as lâminas em rotação contínua ao redor do corpo, desviando golpes corpo a corpo e projéteis comuns.
    - **Turbilhão Cortante** (`hab_turbilhao_cortante`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Alcance: Área curta ao redor (Inimigos adjacentes)*: **Ataque: +11** *(Área)*. Gira no próprio eixo desferindo cortes horizontais contra todos os oponentes próximos.
    - **Fluxo Acrobático** (`hab_fluxo_acrobatico`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +2` no turno imediatamente seguinte a uma esquiva bem-sucedida.
    - **Tempestade de Cortes** (`hab_tempestade_cortes`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +18**. Investida acrobática que desfere uma rajada fulminante de estocadas e cortes em fração de segundo.

---

## 4. Dançarino das Sombras (`cls_dancarino_sombras`) — *Evolução Intermediária da Árvore 4 (Via Furtividade e Emboscada)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle (Híbrida — 2 especialidades).
- **Identidade:** Mestre da ocultação tática, emboscadas relâmpago e neutralização silenciosa de alvos isolados. Evolui para `Mestre das Sombras`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, armas emparelhadas) e armas leves de arremesso.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **10** | **40** | **0** | **0** |
| **10** | 8 | **40** | **16** | **20** | **60** | **0** | **0** |
| **20** | 12 | **56** | **24** | **30** | **80** | **0** | **10** |
| **30** | 16 | **72** | **32** | **50** | **100** | **0** | **10** |
| **40** | 21 | **92** | **42** | **60** | **130** | **0** | **20** |
| **50** | 26 | **112** | **52** | **80** | **160** | **0** | **20** |
| **60** | 32 | **136** | **64** | **100** | **190** | **0** | **30** |
- **Habilidades de Classe (Aprovadas):**
    - **Emboscada Letal** (`hab_emboscada_letal`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 8 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +11**. Sobe para **Ataque: +15** se o alvo estiver desprevenido, flanqueado ou incapacitado.
    - **Manto de Penumbra** (`hab_manto_penumbra`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 9 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +14**. Funde-se às sombras do ambiente ao mover-se, ocultando sua presença visual e facilitando aproximações furtivas.
    - **Corte Paralisante** (`hab_corte_paralisante`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 12 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo) | Duração: 1 turno*: **Ataque: +11**. Atinge nervos e tendões das pernas do alvo, imobilizando-o no lugar até o próximo turno.
    - **Predador das Sombras** (`hab_predador_sombras`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +4` contra alvos isolados (sem aliados adjacentes a eles) ou que ainda não tenham agido no combate.
    - **Execução Silenciosa** (`hab_execucao_silenciosa`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 17 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +18**. Avanço instantâneo pelas costas do alvo com perfuração profunda em ponto vital, abafando qualquer grito no impacto.

---

## 5. Duelista (`cls_duelista`) — *Evolução Avançada da Árvore 4 (Via Dançarino das Lâminas)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate físico (Especializada).
- **Identidade:** Ápice da esgrima leve e velocidade de combate singular, capaz de desviar golpes colossais com precisão cirúrgica e perfurar brechas de armaduras pesadas.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, floretes, armas emparelhadas).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **40** | **60** | **0** | **10** |
| **10** | 15 | **68** | **30** | **60** | **80** | **0** | **10** |
| **20** | 21 | **92** | **42** | **80** | **110** | **0** | **20** |
| **30** | 27 | **116** | **54** | **100** | **150** | **0** | **30** |
| **40** | 34 | **144** | **68** | **130** | **180** | **0** | **40** |
| **50** | 42 | **176** | **84** | **160** | **220** | **0** | **50** |
| **60** | 50 | **208** | **100** | **190** | **260** | **0** | **60** |
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Estocada Relâmpago** (`hab_estocada_relampago`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +19**. Avanço quase invisível a olho nu que perfura frestas de armaduras pesadas e escudos.
    - **Deflexão Mestre** (`hab_deflexao_mestre`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 15 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +13**. Redireciona o eixo de força de ataques inimigos com toques mínimos da lâmina; se anular ou bloquear um ataque corpo a corpo, concede `Ataque: +6` no próximo golpe.
    - **Ciclone de Lâminas** (`hab_ciclone_laminas`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 19 Mana | Recarga: 3 turnos | Alcance: Área média ao redor (Inimigos)*: **Ataque: +18** *(Área)*. Desloca-se em alta velocidade entre os oponentes próximos, cortando todos na zona.
    - **Maestria da Lâmina Leve** (`hab_maestria_lamina_leve`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Todos os ataques com armas leves recebem `Ataque: +4` adicional.
    - **Dança das Mil Estocadas** (`hab_danca_mil_estocadas`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +29**. Técnica suprema da esgrima veloz que concentra dezenas de perfurações simultâneas em pontos vitais, estilhaçando placas de armadura.

---

## 6. Mestre das Sombras (`cls_mestre_sombras`) — *Evolução Avançada da Árvore 4 (Via Dançarino das Sombras)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle (Híbrida — 2 especialidades).
- **Identidade:** Ápice da furtividade, velocidade extrema (`AGI 300` no Nível 60) e neutralização instantânea nas sombras.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, espadas curtas, armas emparelhadas) e armas leves de arremesso.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **30** | **70** | **0** | **10** |
| **10** | 15 | **68** | **30** | **40** | **100** | **0** | **10** |
| **20** | 21 | **92** | **42** | **60** | **130** | **0** | **20** |
| **30** | 27 | **116** | **54** | **80** | **170** | **0** | **30** |
| **40** | 34 | **144** | **68** | **100** | **210** | **0** | **40** |
| **50** | 42 | **176** | **84** | **120** | **260** | **0** | **50** |
| **60** | 50 | **208** | **100** | **150** | **300** | **0** | **60** |

> *(Nota: Ao atingir o teto comum de `300` de `AGI` (`MOD_AGI = 30`), o Mestre das Sombras alcança esquiva periódica base a cada `6` ataques direcionados (`⌈90 / √300⌉ = 6`), direcionando o restante do orçamento para `FOR` e `VIT`).*
> 
- **Habilidades de Classe (Aprovadas — Teto Comum):**
    - **Golpe Fantasma** (`hab_golpe_fantasma`) — *Ativa | Desbloqueio: Nv. 1 | Custo: 13 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +18**. Sobe para **Ataque: +24** se o alvo estiver desprevenido, flanqueado ou incapacitado.
    - **Dissolução nas Sombras** (`hab_dissolucao_sombras`) — *Ativa | Desbloqueio: Nv. 15 | Custo: 15 Mana | Recarga: 3 turnos | Duração: 1 turno*: **Defesa: +22**. Desfaz a presença física em uma névoa sombria enquanto se desloca, tornando-se praticamente indetectável até atacar.
    - **Prisão de Sombras** (`hab_prisao_sombras`) — *Ativa | Desbloqueio: Nv. 30 | Custo: 18 Mana | Recarga: 3 turnos | Alcance: Curto a Médio (1 alvo) | Duração: 1 turno*: **Ataque: +17**. Fixa a sombra do alvo ao solo com lâminas ou energia sombria, imobilizando-o completamente até o próximo turno.
    - **Passo Intangível** (`hab_passo_intangivel`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Ataque: +5` em ataques realizados pelas costas ou a partir de ocultação.
    - **Sentença do Eclipse** (`hab_sentenca_eclipse`) — *Ativa | Desbloqueio: Nv. 60 | Custo: 26 Mana | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: **Ataque: +33**. Desaparece da linha de visão e surge instantaneamente no ponto cego do alvo, desferindo um corte fulminante.