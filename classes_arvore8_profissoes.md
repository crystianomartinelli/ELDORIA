# classes_arvore8_profissoes.md

**Versão:** 1.1
**Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`
**Status do Módulo:** (Fazendeiro, Forrageador, Lenhador, Minerador, Ferreiro, Alfaiate, Herbalista, Alquimista, Encantador e Médico de Combate)

> **Nota Geológica e de Sistema:** Em Eldoria, a alta concentração ambiental de mana condensa todos os minérios naturalmente em **pepitas sólidas** — não existem veios contínuos nem minério em pó natural. Além disso, todas as classes deste módulo operam no **Rank Básico** (`Nível 0` a `60`, orçamento de `0` a `12` `MOD`).
> 

---

## 1. Fazendeiro (`cls_fazendeiro`) — *Profissão de Cultivo e Manejo*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Especialista em cultivo agrícola, fertilidade de solo, manejo de criações e colheita de safras comuns ou sensíveis à mana.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e ferramentas agrícolas improvisadas (foices curtas, facões).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Couro comum e roupas simples *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **12** | **5** | **10** | **0** | **0** | **5** |
| **20** | 2 | **16** | **5** | **15** | **0** | **0** | **10** |
| **30** | 4 | **24** | **8** | **25** | **0** | **0** | **20** |
| **40** | 6 | **32** | **12** | **35** | **0** | **0** | **30** |
| **50** | 9 | **44** | **18** | **50** | **10** | **0** | **35** |
| **60** | 12 | **56** | **24** | **65** | **10** | **0** | **50** |
- **Habilidades de Classe (Aprovadas):**
    - **Leitura de Solo** (`hab_leitura_solo`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 2 Mana | Recarga: Instantânea | Alcance: Toque*: Analisa imediatamente a umidade, nutrientes e saturação de mana da terra, identificando quais culturas prosperam no local.
    - **Semeadura Vigorosa** (`hab_semeadura_vigorosa`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Alcance: Área de plantio*: Infunde mana leve nas sementes plantadas, acelerando a germinação e aumentando a resistência da lavoura contra pragas comuns.
    - **Colheita Íntegra** (`hab_colheita_integra`) — *Passiva | Desbloqueio: Nv. 30 | Permanente*: Garante que grãos, frutos e raízes cultivados sejam colhidos sem desperdício ou danos estruturais, preservando o rendimento máximo da safra.
    - **Vigor da Lavoura** (`hab_vigor_lavoura`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Reduz o desgaste físico durante trabalhos contínuos sob sol ou chuva e dobra a recuperação de Mana em Descansos Curtos (`25%` → `50%`).
    - **Cultivo de Safra Excepcional** (`hab_cultivo_safra_excepcional`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 8 Mana | Alcance: Área de plantio*: Permite cultivar e estabilizar plantas agrícolas raras ou sensíveis à mana que murchariam nas mãos de trabalhadores comuns.

---

## 2. Forrageador (`cls_forrageador`) — *Profissão de Coleta Botânica e Extração Sensível*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Coleta (Sem habilidades de combate).
- **Identidade:** Rastreador e coletor especializado em localizar, extrair e preservar ervas raras, fungos mágicos, resinas e ingredientes frágeis sem romper suas propriedades ativas.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, facas de coleta, espadas curtas).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Couro comum e roupas leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **5** | **0** | **0** |
| **10** | 1 | **12** | **5** | **0** | **10** | **5** | **0** |
| **20** | 2 | **16** | **5** | **0** | **15** | **10** | **0** |
| **30** | 4 | **24** | **8** | **0** | **25** | **20** | **0** |
| **40** | 6 | **32** | **12** | **0** | **35** | **30** | **0** |
| **50** | 9 | **44** | **18** | **0** | **50** | **35** | **10** |
| **60** | 12 | **56** | **24** | **0** | **65** | **50** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Faro Botânico** (`hab_faro_botanico`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 2 Mana | Alcance: Médio (ao redor)*: Aguça os sentidos para detectar a assinatura de ervas medicinais, venenosas ou mágicas ocultas na vegetação próxima.
    - **Corte Cirúrgico de Colheita** (`hab_corte_cirurgico_colheita`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 3 Mana | Alcance: Toque*: Realiza a extração precisa de raízes, esporos ou seivas delicadas sem contaminar ou dissipar a energia do ingrediente.
    - **Passo de Mata** (`hab_passo_mata`) — *Passiva | Desbloqueio: Nv. 30 | Permanente*: Permite deslocar-se por terrenos acidentados, matas fechadas e pântanos sem perder equilíbrio nem danificar espécimes ao redor.
    - **Preservação de Espécime** (`hab_preservacao_especime`) — *Ativa (Ofício) | Desbloqueio: Nv. 45 | Custo: 5 Mana | Alcance: Toque*: Sela temporariamente a vitalidade de ervas e ingredientes recém-colhidos, impedindo que percam potência antes de serem entregues a um Herbalista.
    - **Extração de Flora Excepcional** (`hab_extracao_flora_excepcional`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 8 Mana | Alcance: Toque*: Habilidade exclusiva da classe; permite colher intactas plantas mágicas e ingredientes excepcionais que secam, explodem ou se desfazem se tocados por não-forrageadores.

---

## 3. Lenhador (`cls_lenhador`) — *Profissão de Extração Florestal e Madeiras Especiais*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`10` no Nv. 0 até `70` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Coleta (Sem habilidades de combate).
- **Identidade:** Especialista em derrubada controlada, corte estrutural e extração de madeiras comuns e árvores mágicas especiais que resistem a ferramentas comuns.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Machados de mão e machados de lenhador *(armas leves e médias)*.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Couro comum e couro endurecido *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **10** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **15** | **5** | **15** | **0** | **0** | **0** |
| **20** | 2 | **20** | **5** | **15** | **0** | **0** | **10** |
| **30** | 4 | **30** | **8** | **30** | **0** | **0** | **15** |
| **40** | 6 | **40** | **12** | **40** | **0** | **0** | **25** |
| **50** | 9 | **55** | **18** | **60** | **0** | **0** | **35** |
| **60** | 12 | **70** | **24** | **80** | **0** | **0** | **45** |
- **Habilidades de Classe (Aprovadas):**
    - **Leitura de Veios** (`hab_leitura_veios`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 2 Mana | Alcance: Toque*: Identifica a densidade, direção das fibras e pontos de tensão de troncos, garantindo cortes limpos e queda controlada.
    - **Talho Limpo** (`hab_talho_limpo`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Alcance: Corpo a corpo (árvore/madeira)*: Canaliza mana na lâmina do machado para atravessar troncos espessos sem lascar ou esmagar o cerne da madeira.
    - **Fôlego de Derrubada** (`hab_folego_derrubada`) — *Passiva | Desbloqueio: Nv. 30 | Permanente*: Aumenta a resistência física em trabalhos contínuos de corte e transporte de toras pesadas.
    - **Desbaste Estrutural** (`hab_desbaste_estrutural`) — *Ativa (Ofício) | Desbloqueio: Nv. 45 | Custo: 6 Mana | Alcance: Toque*: Separa casca, alburno e cerne com precisão milimétrica, preparando tábuas e vigas prontas para uso artesanal ou forja.
    - **Colheita de Árvore Mágica** (`hab_colheita_arvore_magica`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 9 Mana | Alcance: Corpo a corpo (árvore mágica)*: Habilidade exclusiva da classe; permite cortar, extrair e trabalhar madeiras de árvores mágicas especiais sem que petrifiquem, estilhacem ou percam sua condutividade arcana.

---

## 4. Minerador (`cls_minerador`) — *Profissão de Extração de Pepitas e Cristais Especiais*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`10` no Nv. 0 até `70` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Coleta (Sem habilidades de combate).
- **Identidade:** Especialista em prospecção subterrânea, escavação segura e extração intacta de **pepitas metálicas** e cristais especiais condensados pela mana de Eldoria, inacessíveis a trabalhadores comuns.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Picaretas, martelos de mineração e armas leves.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Couro comum e couro endurecido *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **10** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **15** | **5** | **15** | **0** | **0** | **0** |
| **20** | 2 | **20** | **5** | **15** | **0** | **0** | **10** |
| **30** | 4 | **30** | **8** | **30** | **0** | **0** | **15** |
| **40** | 6 | **40** | **12** | **40** | **0** | **0** | **25** |
| **50** | 9 | **55** | **18** | **60** | **0** | **0** | **35** |
| **60** | 12 | **70** | **24** | **80** | **0** | **0** | **45** |
- **Habilidades de Classe (Aprovadas):**
    - **Sondagem de Pepitas** (`hab_sondagem_pepitas`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 2 Mana | Alcance: Curto (parede rochosa)*: Golpeia a rocha e interpreta a ressonância de mana, detectando ninhos de **pepitas sólidas**, cavidades ocultas e riscos de desabamento.
    - **Golpe de Clivagem** (`hab_golpe_clivagem`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Alcance: Corpo a corpo (rocha/pepita)*: Direciona o impacto exatamente na linha de fratura da rocha matriz, liberando **pepitas inteiras** sem partir ou lascar cristais internos.
    - **Sentido Subterrâneo** (`hab_sentido_subterraneo`) — *Passiva | Desbloqueio: Nv. 30 | Permanente*: Adapta a visão e a orientação espacial à escuridão de minas e cavernas profundas, identificando gases tóxicos ou instabilidade estrutural.
    - **Escavação Firme** (`hab_escavacao_firme`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta o rendimento contínuo na abertura de galerias e reduz o desgaste físico durante longas jornadas de escavação.
    - **Extração de Pepita Excepcional** (`hab_extracao_pepita_excepcional`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 9 Mana | Alcance: Corpo a corpo (pepita especial)*: Habilidade exclusiva da classe; permite extrair intactas **pepitas mágicas** e cristais condensados especiais (como Mitril bruto ou pepitas rúnicas) que se estilhaçam ou perdem sua carga de mana se minerados por outras classes.

---

## 5. Ferreiro (`cls_ferreiro`) — *Profissão de Forja Assistida pelo Sistema*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`10` no Nv. 0 até `70` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Artesão abençoado pelo Sistema capaz de moldar **pepitas e lingotes metálicos** (comuns ou mágicos) e materiais de monstros diretamente pela imaginação e canalização de mana, dispensando forja física e ferramentas para criar equipamentos oficiais reconhecidos pelo Sistema. *(Pessoas sem a classe podem forjar itens comuns como pregos ou talheres manualmente com forja e ferramentas, mas tais objetos não são reconhecidos pelo Sistema).*
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Martelos e armas leves ou médias.
    - **Escudos:** Permitidos.
    - **Armaduras:** Couro endurecido e armaduras metálicas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **10** | **5** | **5** | **0** | **0** | **0** |
| **10** | 1 | **15** | **5** | **10** | **0** | **5** | **0** |
| **20** | 2 | **20** | **5** | **15** | **0** | **10** | **0** |
| **30** | 4 | **30** | **8** | **25** | **0** | **20** | **0** |
| **40** | 6 | **40** | **12** | **35** | **0** | **30** | **0** |
| **50** | 9 | **55** | **18** | **50** | **0** | **40** | **5** |
| **60** | 12 | **70** | **24** | **65** | **0** | **50** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Forja do Sistema** (`hab_forja_sistema`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 4 Mana + Materiais | Alcance: Pessoal*: Dispensa bigorna, fornalha ou ferramentas. O Ferreiro toca nas **pepitas metálicas**, ligas purificadas ou materiais de monstros e os molda mentalmente na forma desejada, gerando uma arma, escudo ou armadura reconhecida oficialmente pelo Sistema (avaliável pela habilidade *Identificar*).
    - **Avaliação de Liga e Matriz** (`hab_avaliacao_liga_matriz`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 2 Mana | Alcance: Toque*: Examina **pepitas brutas**, ligas fundidas, partes de monstros ou equipamentos danificados, identificando sua pureza, compatibilidade e integridade estrutural.
    - **Restauração Estrutural** (`hab_restauracao_estrutural`) — *Ativa (Ofício) | Desbloqueio: Nv. 30 | Custo: 5 Mana + Material compatível | Alcance: Toque*: Reconstitui armas, escudos ou armaduras quebradas utilizando material compatível, devolvendo o item ao estado íntegro reconhecido pelo Sistema.
    - **Refino de Proporção** (`hab_refino_proporcao`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Reduz o desperdício de matéria-prima durante a *Forja do Sistema* e garante equilíbrio perfeito nas proporções estruturais do equipamento criado.
    - **Forja de Materiais Superiores** (`hab_forja_materiais_superiores`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 10 Mana + Materiais | Alcance: Pessoal*: Permite aplicar a *Forja do Sistema* em **pepitas e ligas de alta densidade mágica** e partes de monstros poderosos (como Mitril, Aço Rúnico, Adamantina ou Aço Dracônico) sem colapso estrutural.

---

## 6. Alfaiate (`cls_alfaiate`) — *Profissão de Confecção e Vestes do Sistema*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Artesão têxtil capaz de confeccionar roupas comuns manualmente e utilizar o auxílio direto do Sistema (processo análogo ao do Ferreiro) para transformar tecidos, couros finos e fibras de monstros em vestes e mantos reconhecidos como itens oficiais pelo Sistema.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (tesouras de corte, agulhas longas, adagas).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Roupas comuns, vestes de tecido e couro leve *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **5** | **0** | **0** |
| **10** | 1 | **12** | **5** | **0** | **10** | **5** | **0** |
| **20** | 2 | **16** | **5** | **0** | **15** | **10** | **0** |
| **30** | 4 | **24** | **8** | **0** | **25** | **20** | **0** |
| **40** | 6 | **32** | **12** | **0** | **35** | **30** | **0** |
| **50** | 9 | **44** | **18** | **0** | **50** | **35** | **10** |
| **60** | 12 | **56** | **24** | **0** | **65** | **50** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Costura do Sistema** (`hab_costura_sistema`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 4 Mana + Materiais | Alcance: Pessoal*: Processo análogo à *Forja do Sistema*. O Alfaiate toca em tecidos, linhas, couros tratados ou membranas de monstros e os molda mentalmente, gerando vestes, mantos ou armaduras leves reconhecidas oficialmente pelo Sistema (avaliáveis por *Identificar*).
    - **Leitura de Trama e Fibra** (`hab_leitura_trama_fibra`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 2 Mana | Alcance: Toque*: Identifica a resistência, flexibilidade e condutividade de mana de qualquer tecido, pele ou fibra de monstro antes da confecção.
    - **Remendo Perfeito** (`hab_remendo_perfeito`) — *Ativa (Ofício) | Desbloqueio: Nv. 30 | Custo: 4 Mana + Tecido compatível | Alcance: Toque*: Restaura vestes, mantos e equipamentos leves rasgados ou queimados, devolvendo sua integridade e registro no Sistema.
    - **Caimento Anatômico** (`hab_caimento_anatomico`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Garante ajuste ergonômico impecável às peças criadas, evitando qualquer penalidade de mobilidade ou restrição de movimentos para o usuário.
    - **Tecelagem de Fibras Mágicas** (`hab_tecelagem_fibras_magicas`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 9 Mana + Materiais | Alcance: Pessoal*: Permite aplicar a *Costura do Sistema* em sedas arcanas, peles de monstros superiores e fibras elementais sem romper sua estrutura mágica.

---

## 7. Herbalista (`cls_herbalista`) — *Profissão Exclusiva de Preparos e Consumíveis*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`6` no Nv. 0 até `42` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Única classe capaz de preparar **poções, pomadas, pós, antídotos, bombas de fumaça e consumíveis em geral** por meio de decocção, maceração e mistura de ingredientes botânicos e orgânicos.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, bastões curtos).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Roupas comuns e vestes leves *(sem armaduras metálicas ou pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **6** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **9** | **5** | **0** | **5** | **10** | **0** |
| **20** | 2 | **12** | **5** | **0** | **10** | **15** | **0** |
| **30** | 4 | **18** | **8** | **0** | **15** | **30** | **0** |
| **40** | 6 | **24** | **12** | **0** | **25** | **40** | **0** |
| **50** | 9 | **33** | **18** | **0** | **35** | **55** | **5** |
| **60** | 12 | **42** | **24** | **0** | **45** | **70** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Preparo de Consumíveis** (`hab_preparo_consumiveis`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 3 Mana + Ingredientes | Alcance: Pessoal*: Combina ervas, raízes, seivas e reagentes orgânicos para criar **poções básicas, pomadas cicatrizantes, pós medicinais, antídotos simples e bombas de fumaça** reconhecidos pelo Sistema.
    - **Identificação de Princípio Ativo** (`hab_identificacao_principio_ativo`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 2 Mana | Alcance: Toque*: Analisa ingredientes botânicos ou misturas desconhecidas, revelando sua toxicidade, efeitos terapêuticos e compatibilidade de combinação.
    - **Destilação Concentrada** (`hab_destilacao_concentrada`) — *Ativa (Ofício) | Desbloqueio: Nv. 30 | Custo: 5 Mana + Ingredientes | Alcance: Pessoal*: Refina extratos líquidos e pós durante a mistura, aumentando a pureza e a estabilidade de **poções, antídotos e preparados táticos** (como bombas de fumaça densa ou irritante).
    - **Dosagem Precisa** (`hab_dosagem_precisa`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Evita perda de potência durante a fervura ou maceração e permite extrair doses extras quando trabalha com ingredientes frescos coletados por um *Forrageador*.
    - **Síntese de Consumíveis Superiores** (`hab_sintese_consumiveis_superiores`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 9 Mana + Ingredientes Raros | Alcance: Pessoal*: Permite manipular ingredientes de flora excepcional para produzir **poções avançadas, antídotos de amplo espectro, pomadas regenerativas e bombas alquímicas complexas**.

---

## 8. Alquimista (`cls_alquimista`) — *Profissão de Purificação e Ligas Metálicas*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`6` no Nv. 0 até `42` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Especialista em transformação da matéria sólida, **purificação de pepitas brutas**, estabilização de cristais de mana e **fusão de ligas metálicas especiais**. *(Não fabrica poções, pomadas ou consumíveis botânicos — domínio exclusivo do Herbalista).*
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves (adagas, cajados curtos).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Roupas comuns e vestes leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **6** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **9** | **5** | **0** | **0** | **15** | **0** |
| **20** | 2 | **12** | **5** | **0** | **5** | **20** | **0** |
| **30** | 4 | **18** | **8** | **0** | **10** | **35** | **0** |
| **40** | 6 | **24** | **12** | **0** | **15** | **45** | **0** |
| **50** | 9 | **33** | **18** | **0** | **20** | **65** | **5** |
| **60** | 12 | **42** | **24** | **0** | **25** | **80** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Purificação de Pepitas** (`hab_purificacao_pepitas`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 4 Mana + Pepitas Brutas | Alcance: Toque*: Remove escória, impurezas rochosas e distorções de mana de **pepitas sólidas** extraídas por mineradores, convertendo-as em metal puro ou lingotes refinados prontos para a forja.
    - **Análise Elemental da Matéria** (`hab_analise_elemental_materia`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 2 Mana | Alcance: Toque*: Examina **pepitas**, cristais, ossos ou escamas de monstros, revelando sua densidade molecular, ponto de fusão e afinidade elemental.
    - **Estabilização de Cristal e Mana** (`hab_estabilizacao_cristal_mana`) — *Ativa (Ofício) | Desbloqueio: Nv. 30 | Custo: 6 Mana + Material | Alcance: Toque*: Harmoniza a carga mágica instável de **pepitas mágicas** e núcleos de monstros, impedindo que rejeitem a fusão ou dissipem energia durante o processamento.
    - **Catalisação Limpa** (`hab_catalisacao_limpa`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Reduz o custo de mana e evita perda de massa durante processos repetidos de purificação e separação de elementos.
    - **Fusão de Ligas Especiais** (`hab_fusao_ligas_especiais`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 10 Mana + Metais/Materiais Purificados | Alcance: Pessoal*: Funde dois ou mais metais purificados (ou metal com essência sólida de monstro) em **ligas metálicas híbridas inéditas** (como Aço Rúnico, Liga de Mitril ou Bronze Arcano) para uso exclusivo de *Ferreiros*.

---

## 9. Encantador (`cls_encantador`) — *Profissão de Runas e Infusão de Equipamentos*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Frágil** (`6` no Nv. 0 até `42` no Nv. 60 — ver Tabela 3.1.C de `regras_sistema.md`).
- **Especialidade Funcional:** Profissão / Produção (Sem habilidades de combate).
- **Identidade:** Erudito arcano que grava runas e infunde propriedades mágicas permanentes ou temporárias em armas, escudos, armaduras e vestes reconhecidas pelo Sistema.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Cajados, varinhas e adagas *(armas leves)*.
    - **Escudos:** Não permitidos.
    - **Armaduras:** Roupas comuns e vestes de tecido *(sem armaduras metálicas ou pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **6** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **9** | **5** | **0** | **0** | **15** | **0** |
| **20** | 2 | **12** | **5** | **0** | **5** | **20** | **0** |
| **30** | 4 | **18** | **8** | **0** | **10** | **35** | **0** |
| **40** | 6 | **24** | **12** | **0** | **15** | **45** | **0** |
| **50** | 9 | **33** | **18** | **0** | **20** | **65** | **5** |
| **60** | 12 | **42** | **24** | **0** | **25** | **80** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Gravação Rúnica Básica** (`hab_gravacao_runica_basica`) — *Ativa (Ofício) | Desbloqueio: Nv. 1 | Custo: 4 Mana + Cristal de Mana | Alcance: Toque*: Inscreve uma runa funcional em um item reconhecido pelo Sistema, concedendo efeito utilitário menor (ex.: luminosidade, leveza ou resistência térmica) ou bônus inicial de `+1` em `MOD_Arma` / `Defesa`.
    - **Leitura de Encantamento** (`hab_leitura_encantamento`) — *Ativa (Ofício) | Desbloqueio: Nv. 15 | Custo: 2 Mana | Alcance: Toque*: Examina equipamentos encantados ou artefatos rúnicos, revelando a estrutura das runas gravadas, sua carga restante e eventuais falhas de selamento.
    - **Infusão Elemental** (`hab_infusao_elemental`) — *Ativa (Ofício) | Desbloqueio: Nv. 30 | Custo: 6 Mana + Cristal Elemental | Alcance: Toque*: Vincula uma afinidade elemental (Fogo, Gelo, Raio ou Vento) a uma arma ou armadura do Sistema, permitindo que o portador canalize esse elemento em seus golpes ou proteções.
    - **Ancoragem de Mana** (`hab_ancoragem_mana`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Estabiliza o fluxo arcano de itens encantados, evitando que a runa se desgaste rapidamente ou entre em conflito com materiais mágicos.
    - **Encantamento Mestre** (`hab_encantamento_mestre`) — *Ativa (Ofício) | Desbloqueio: Nv. 60 | Custo: 10 Mana + Núcleo Mágico | Alcance: Toque*: Grava selos arcanos de alta potência em equipamentos forjados ou costurados com materiais superiores, elevando sua capacidade ofensiva (`MOD_Arma`) ou defensiva (`Defesa`) até o limite permitido pelo Rank do item.

---

## 10. Médico de Combate (`cls_medico_combate`) — *Profissão Híbrida de Diagnóstico e Precisão Anatômica*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Híbrida (Combate Cirúrgico + Suporte Diagnóstico — **sem habilidades de cura ou remoção de status**).
- **Identidade:** Especialista clínico e tático capaz de realizar **diagnósticos instantâneos por toque** (identificando qualquer veneno, doença, maldição ou status negativo e indicando exatamente qual poção, item ou magia cura o alvo) e aplicar **leitura anatômica completa** em combate para desferir golpes cirúrgicos em pontos fracos. *(Não possui magias de cura nem remove condições diretamente).*
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Armas leves e perfurantes (bisturis de combate, adagas, estiletes, espadas curtas).
    - **Escudos:** Não permitidos.
    - **Armaduras:** Roupas leves e couro comum *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **5** | **0** | **0** |
| **10** | 1 | **12** | **5** | **0** | **10** | **5** | **0** |
| **20** | 2 | **16** | **5** | **0** | **15** | **10** | **0** |
| **30** | 4 | **24** | **8** | **0** | **25** | **20** | **0** |
| **40** | 6 | **32** | **12** | **0** | **35** | **30** | **0** |
| **50** | 9 | **44** | **18** | **0** | **50** | **35** | **10** |
| **60** | 12 | **56** | **24** | **0** | **65** | **50** | **10** |
- **Habilidades de Classe (Aprovadas):**
    - **Diagnóstico por Toque** (`hab_diagnostico_toque`) — *Ativa (Suporte) | Desbloqueio: Nv. 1 | Custo: 2 Mana | Recarga: Instantânea | Alcance: Toque*: Ao tocar um aliado ou criatura, identifica instantaneamente qualquer **status negativo, veneno, doença, parasita ou trauma interno**, revelando também **qual poção, antídoto, item ou magia específica** é necessária para curá-lo. *(Não cura nem remove o efeito).*
    - **Leitura Anatômica** (`hab_leitura_anatomica`) — *Ativa (Combate/Análise) | Desbloqueio: Nv. 15 | Custo: 3 Mana | Alcance: Curto (visual)*: Mapeia em tempo real a estrutura muscular, vascular e nervosa de um inimigo (humanoide ou monstro), revelando seus pontos vitais e vulnerabilidades estruturais.
    - **Estocada em Ponto Vital** (`hab_estocada_ponto_vital`) — *Ativa (Combate — Dano) | Desbloqueio: Nv. 30 | Custo: 4 Mana | Recarga: 2 turnos | Alcance: Corpo a corpo*: Desfere um golpe preciso em tendões, artérias ou juntas expostas identificadas pela *Leitura Anatômica*, causando **`Dano: +2`** (com escalonamento de `AGI`) e reduzindo a mobilidade do alvo por `1` turno.
    - **Triagem de Campo** (`hab_triagem_campo`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Permite executar *Diagnóstico por Toque* sem gastar ação principal e maximiza a eficiência de **poções, pomadas ou antídotos** aplicados pelo próprio Médico de Combate em um paciente diagnosticado.
    - **Cirurgia Letal** (`hab_cirurgia_letal`) — *Ativa (Combate — Dano) | Desbloqueio: Nv. 60 | Custo: 7 Mana | Recarga: 3 turnos | Alcance: Corpo a corpo*: Golpeia diretamente um órgão crítico ou núcleo vital mapeado pela *Leitura Anatômica*, ignorando parte da proteção física do alvo e causando **`Dano: +4`** (com escalonamento de `AGI`).