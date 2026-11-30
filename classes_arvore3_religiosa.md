# classes_arvore3_religiosa.md

**Versão:** 3.3 | **Índice Mestre:** `indice_geral_classes.md` | **Regras:** `regras_sistema.md`

> **Nota:** Este módulo reúne todas as fichas mecânicas oficiais da **Árvore 3 (Religiosa)**, abrangendo do Rank Básico (`Acólito`) até todas as ramificações do Rank Avançado (`Arauto Divino`, `Paladino` e `Inquisidor`). Todas as magias, milagres e curas somam o `MOD_Arma` empunhado, operando estritamente com `Ataque` e `Defesa` unificados, sem dano elemental ou vantagens por tipo de criatura.
> 

---

## 1. Acólito (`cls_acolito`) — *Raiz da Árvore 3*

- **Rank:** Básico (`Nível 0` a `60` — orçamento total de `0` a `12` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`8` no Nv. 0 até `56` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Cura e Suporte (Especializada).
- **Identidade:** Iniciado nos templos e ordens da fé, canalizando orações simples para fechar ferimentos leves, purificar enfermidades comuns e amparar aliados. Evolui para `Clérigo`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Maças leves, bordões e armas leves (adagas, espadas curtas).
    - **Escudos:** Escudos leves permitidos.
    - **Armaduras:** Vestes religiosas e armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 0 | **8** | **5** | **0** | **0** | **5** | **0** |
| **10** | 1 | **12** | **5** | **0** | **0** | **15** | **0** |
| **20** | 2 | **16** | **5** | **0** | **0** | **15** | **10** |
| **30** | 4 | **24** | **8** | **0** | **0** | **35** | **10** |
| **40** | 6 | **32** | **12** | **0** | **10** | **45** | **10** |
| **50** | 9 | **44** | **18** | **0** | **10** | **65** | **20** |
| **60** | 12 | **56** | **24** | **0** | **10** | **85** | **30** |
- **Habilidades/Milagres de Classe (Aprovadas — Limites de Rank Básico):**
    - **Toque Restaurador** (`hab_toque_restaurador`) — *Ativa (Milagre) | Desbloqueio: Nv. 1 | Custo: 4 Mana | Conjuração: Instantânea | Recarga: 1 turno | Alcance: Toque (1 aliado)*: Restaura `4 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` do alvo (sem ultrapassar o `PV Máximo`), fechando cortes superficiais e contusões leves.
    - **Bênção de Proteção** (`hab_bencao_protecao`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 4 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Curto (1 aliado) | Duração: 2 turnos*: `Defesa: +4` ao alvo enquanto durar a prece.
    - **Purificar Impureza** (`hab_purificar_impureza`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 5 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Toque (1 alvo)*: Purifica simbolicamente o alvo de venenos comuns, febres ou maldições menores de Rank Básico e restaura `2 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV`.
    - **Devoção Serena** (`hab_devocao_serena`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `+2` a quantidade de `PV` restaurada por qualquer habilidade de cura utilizada pelo personagem.
    - **Luz Repelente** (`hab_luz_repelente`) — *Ativa (Milagre) | Desbloqueio: Nv. 60 | Custo: 7 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (1 alvo)*: `Ataque: +4`. Projeta um feixe concentrado de energia sagrada contra um único alvo.

---

## 2. Clérigo (`cls_clerigo`) — *Evolução Inicial da Árvore 3*

- **Rank:** Inicial (`Nível 0` a `60` — orçamento total de `2` a `20` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`16` no Nv. 0 até `88` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Cura e Suporte (Especializada, com aptidão secundária defensiva/sagrada).
- **Identidade:** Ministro ordenado da fé capaz de canalizar milagres de cura à distância, erguer barreiras sagradas contra impactos devastadores e sustentar grupos inteiros em batalha. Ramifica-se em `Sacerdote` ou `Escudeiro da Luz`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Maças, martelos de guerra leves/médios, bordões e armas leves.
    - **Escudos:** Permitidos.
    - **Armaduras:** Vestes religiosas, armaduras leves e armaduras médias/pesadas de ordem *(sem armas de corte pesadas ou arcos)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 2 | **16** | **5** | **5** | **0** | **15** | **5** |
| **10** | 4 | **24** | **8** | **10** | **0** | **25** | **10** |
| **20** | 6 | **32** | **12** | **10** | **10** | **45** | **10** |
| **30** | 9 | **44** | **18** | **20** | **10** | **55** | **20** |
| **40** | 12 | **56** | **24** | **20** | **10** | **75** | **30** |
| **50** | 16 | **72** | **32** | **30** | **10** | **95** | **40** |
| **60** | 20 | **88** | **40** | **40** | **10** | **115** | **50** |
- **Habilidades/Milagres de Classe (Aprovadas — Salto Qualitativo):**
    - **Cura Sagrada** (`hab_cura_sagrada`) — *Ativa (Milagre) | Desbloqueio: Nv. 1 | Custo: 7 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Médio (1 aliado)*: Restaura `10 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente à distância, regenerando ferimentos graves e estancando hemorragias severas.
    - **Égide Luminosa** (`hab_egide_luminosa`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 9 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Curto (Pessoal ou 1 aliado) | Duração: 1 turno*: `Defesa: +14`. Manifesta um escudo de energia sagrada capaz de deter um impacto que destruiria uma estrutura de pedra comum.
    - **Onda de Vitalidade** (`hab_onda_vitalidade`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 13 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área média ao redor (Aliados)*: Restaura `8 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` para todos os aliados na área simultaneamente.
    - **Fé Inabalável** (`hab_fe_inabalavel`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*:todos os milagres de cura e proteção (custo mínimo `1`) e concede `Defesa: +2` permanente ao Clérigo.
    - **Castigo Divino** (`hab_castigo_divino`) — *Ativa (Milagre) | Desbloqueio: Nv. 60 | Custo: 15 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (1 alvo)*: `Ataque: +11`. Invoca um pilar de energia sagrada dos céus que perfura defesas e abre crateras rasas em pedra.

---

## 3. Sacerdote (`cls_sacerdote`) — *Evolução Intermediária da Árvore 3 (Via Cura e Suporte)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`28` no Nv. 0 até `136` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Cura e Suporte (Especializada).
- **Identidade:** Alto ministro da fé especializado em restauração em larga escala, bênçãos coletivas, purificação de maldições graves e barreiras sagradas de sustentação. Evolui para `Arauto Divino`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Maças leves, bordões e armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Escudos leves permitidos.
    - **Armaduras:** Vestes religiosas e armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **28** | **10** | **0** | **10** | **30** | **10** |
| **10** | 8 | **40** | **16** | **0** | **10** | **50** | **20** |
| **20** | 12 | **56** | **24** | **0** | **20** | **70** | **30** |
| **30** | 16 | **72** | **32** | **0** | **20** | **100** | **40** |
| **40** | 21 | **92** | **42** | **0** | **30** | **130** | **50** |
| **50** | 26 | **112** | **52** | **0** | **30** | **160** | **70** |
| **60** | 32 | **136** | **64** | **0** | **40** | **200** | **80** |
- **Habilidades/Milagres de Classe (Aprovadas):**
    - **Luz Restauradora Maior** (`hab_luz_restauradora_maior`) — *Ativa (Milagre) | Desbloqueio: Nv. 1 | Custo: 10 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 aliado)*: Restaura `18 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente, regenerando órgãos perfurados ou fraturas graves sem deixar sequelas.
    - **Cântico de Consagração** (`hab_cantico_consagracao`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 12 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área média (Aliados) | Duração: 2 turnos*: Concede `Ataque: +3` e `Defesa: +8` a todos os aliados dentro da área consagrada.
    - **Santuário de Alívio** (`hab_santuario_alivio`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 16 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área média (Aliados)*: Libera um pulso luminoso contínuo que restaura `14 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` a todos os aliados na área enquanto a luz envolve o alvo e dissipa visualmente impurezas.
    - **Graça Transbordante** (`hab_graca_transbordante`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `+4` o `PV` restaurado por qualquer milagre de cura do Sacerdote e concede `Defesa: +3` permanente.
    - **Milagre da Renovação Plena** (`hab_milagre_renovacao_plena`) — *Ativa (Milagre) | Desbloqueio: Nv. 60 | Custo: 22 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (1 aliado ou Área pequena de aliados)*: Restaura `24 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente dos alvos atingidos.

---

## 4. Escudeiro da Luz (`cls_escudeiro_luz`) — *Evolução Intermediária da Árvore 3 (Via Combate Sagrado)*

- **Rank:** Intermediário (`Nível 0` a `60` — orçamento total de `5` a `32` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`35` no Nv. 0 até `170` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte/Cura (Híbrida — 2 especialidades).
- **Identidade:** Cavaleiro templário em formação que une armadura pesada, armas contundentes ou lâminas consagradas e milagres de linha de frente para proteger aliados e punir inimigos. Evolui para `Paladino` ou `Inquisidor`.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Espadas, maças, martelos de guerra e lanças.
    - **Escudos:** Permitidos (leves e pesados).
    - **Armaduras:** Armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 5 | **35** | **10** | **20** | **10** | **10** | **10** |
| **10** | 8 | **50** | **16** | **30** | **10** | **20** | **20** |
| **20** | 12 | **70** | **24** | **50** | **10** | **30** | **30** |
| **30** | 16 | **90** | **32** | **70** | **20** | **40** | **30** |
| **40** | 21 | **115** | **42** | **90** | **20** | **50** | **50** |
| **50** | 26 | **140** | **52** | **110** | **30** | **60** | **60** |
| **60** | 32 | **170** | **64** | **140** | **30** | **80** | **70** |
- **Habilidades/Milagres de Classe (Aprovadas):**
    - **Golpe Consagrado** (`hab_golpe_consagrado`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 1 | Custo: 8 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +11`. Imbui a arma com energia sagrada, desferindo um impacto capaz de partir armaduras reforçadas.
    - **Baluarte da Fé** (`hab_baluarte_da_fe`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 10 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Pessoal ou 1 aliado próximo | Duração: 2 turnos*: `Defesa: +18`. Projeta uma barreira luminosa acoplada à armadura ou escudo, absorvendo golpes devastadores de monstros pesados.
    - **Imposição de Mãos** (`hab_imposicao_de_maos`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 12 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Toque (Pessoal ou 1 aliado)*: Restaura `12 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente em pleno combate sem exigir postura parada.
    - **Armadura Abençoada** (`hab_armadura_abencoada`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Defesa: +6` permanente enquanto o usuário estiver vestindo armadura ou empunhando escudo.
    - **Veredito Luminoso** (`hab_veredito_luminoso`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 60 | Custo: 16 Mana | Conjuração: Instantânea | Recarga: 4 turnos | Alcance: Corpo a corpo / Onda frontal curta (1 alvo)*: `Ataque: +16`. Desfere um golpe vertical que libera um arco de energia sagrada à frente, rachando o solo e atingindo o alvo com força purificadora.

---

## 5. Arauto Divino (`cls_arauto_divino`) — *Evolução Avançada da Árvore 3 (Via Sacerdote)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Equilibrado** (`48` no Nv. 0 até `208` no Nv. 60 — ver Tabela 3.1.B de `regras_sistema.md`).
- **Especialidade Funcional:** Cura e Suporte (Especializada).
- **Identidade:** Ápice comum da vocação sacerdotal, capaz de restaurar batalhões inteiros, erguer santuários de proteção absoluta contra cercos e anular maldições ou ferimentos letais em segundos.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Maças leves, bordões e armas leves (adagas, espadas curtas, sabres).
    - **Escudos:** Escudos leves permitidos.
    - **Armaduras:** Vestes religiosas e armaduras leves *(sem armaduras pesadas)*.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **48** | **20** | **0** | **20** | **60** | **20** |
| **10** | 15 | **68** | **30** | **0** | **20** | **100** | **30** |
| **20** | 21 | **92** | **42** | **0** | **30** | **140** | **40** |
| **30** | 27 | **116** | **54** | **0** | **40** | **180** | **50** |
| **40** | 34 | **144** | **68** | **0** | **50** | **230** | **60** |
| **50** | 42 | **176** | **84** | **0** | **60** | **280** | **80** |
| **60** | 50 | **208** | **100** | **0** | **80** | **300** | **120** |

> *(Nota: Ao atingir o teto comum de `300` de `INT` (`MOD_INT = 30`), o orçamento restante no Nv. 60 reforça `VIT` e `AGI` para máxima sobrevivência).*
> 
- **Habilidades/Milagres de Classe (Aprovadas — Teto Comum):**
    - **Toque da Ressurreição Menor** (`hab_toque_ressurreicao_menor`) — *Ativa (Milagre) | Desbloqueio: Nv. 1 | Custo: 16 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Longo (1 aliado)*: Restaura `32 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente, regenerando membros gravemente dilacerados e fechando ferimentos mortais.
    - **Cúpula do Santuário** (`hab_cupula_santuario`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 20 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Área média ao redor (Aliados) | Duração: 2 turnos*: `Defesa: +32` para o Arauto Divino e todos os aliados dentro da cúpula, capaz de deter bombardeios mágicos ou golpes de destruição de muralhas.
    - **Hino da Legião Sagrada** (`hab_hino_legiao_sagrada`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 24 Mana | Conjuração: 1 turno (parado) | Recarga: 3 turnos | Alcance: Área ampla (Aliados) | Duração: 2 turnos*: Restaura `24 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` de todos os aliados na área e concede `Ataque: +6` durante o efeito.
    - **Canalizador Supremo da Fé** (`hab_canalizador_supremo_fe`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Aumenta em `+8` o `PV` restaurado por qualquer milagre de cura de cura ou suporte (custo mínimo `1`).
    - **Milagre da Aurora Plena** (`hab_milagre_aurora_plena`) — *Ativa (Milagre) | Desbloqueio: Nv. 60 | Custo: 34 Mana | Conjuração: 1 turno (parado) | Recarga: 4 turnos | Alcance: Longo (Área ampla de aliados)*: Restaura `45 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` a todos os aliados na zona, envolvendo os alvos em luz purificadora e concede `Defesa: +16` por `1` turno.

---

## 6. Paladino (`cls_paladino`) — *Evolução Avançada da Árvore 3 (Via Escudeiro da Luz — Proteção)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Suporte/Defesa (Híbrida — 2 especialidades).
- **Identidade:** Bastião sagrado da linha de frente, focado em defesa intransponível, proteção ativa de aliados, cura imediata em combate e golpes pesados consagrados.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Espadas, maças, martelos de guerra e lanças.
    - **Escudos:** Permitidos (leves e pesados).
    - **Armaduras:** Armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **50** | **10** | **40** | **40** |
| **10** | 15 | **85** | **30** | **70** | **20** | **50** | **50** |
| **20** | 21 | **115** | **42** | **90** | **20** | **70** | **70** |
| **30** | 27 | **145** | **54** | **120** | **30** | **80** | **80** |
| **40** | 34 | **180** | **68** | **150** | **30** | **100** | **100** |
| **50** | 42 | **220** | **84** | **180** | **40** | **120** | **120** |
| **60** | 50 | **260** | **100** | **210** | **50** | **140** | **140** |
- **Habilidades/Milagres de Classe (Aprovadas — Teto Comum):**
    - **Golpe do Guardião Sagrado** (`hab_golpe_guardiao_sagrado`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +16`. Desfere um golpe pesado envolto em energia sagrada que repele o inimigo e quebra sua postura ofensiva.
    - **Égide do Juramento** (`hab_egide_juramento`) — *Ativa (Milagre) | Desbloqueio: Nv. 15 | Custo: 18 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Pessoal e aliados próximos (Área curta) | Duração: 2 turnos*: `Defesa: +36` para o Paladino e `Defesa: +20` para aliados adjacentes, formando uma muralha sagrada quase impenetrável.
    - **Mão Salvadora** (`hab_mao_salvadora`) — *Ativa (Milagre) | Desbloqueio: Nv. 30 | Custo: 18 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Curto (Pessoal ou 1 aliado)*: Restaura `24 + MOD_ARMA + MOD_INT + MOD_HABILIDADE` de `PV` instantaneamente em meio ao combate.
    - **Aura de Proteção Inabalável** (`hab_aura_protecao_inabalavel`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Concede `Defesa: +10` permanente ao Paladino e `Defesa: +4` a todos os aliados próximos.
    - **Bastião Celestial** (`hab_bastiao_celestial`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 60 | Custo: 28 Mana | Conjuração: Instantânea | Recarga: 4 turnos | Alcance: Corpo a corpo / Onda frontal (1 alvo ou estrutura)*: `Ataque: +24`. Canaliza todo o poder do juramento na arma ou escudo, desferindo uma onda de choque sagrada que abre crateras no solo e concede `Defesa: +24` ao Paladino até o próximo turno.

---

## 7. Inquisidor (`cls_inquisidor`) — *Evolução Avançada da Árvore 3 (Via Escudeiro da Luz — Execução)*

- **Rank:** Avançado (`Nível 0` a `60` — orçamento total de `10` a `50` `MOD`).
- **Perfil de `PV-Base`:** **Robusto** (`60` no Nv. 0 até `260` no Nv. 60 — ver Tabela 3.1.A de `regras_sistema.md`).
- **Especialidade Funcional:** Combate e Controle/Julgamento (Híbrida — 2 especialidades).
- **Identidade:** Executor implacável das ordens religiosas, especializado em caçar alvos prioritários, anular barreiras mágicas, imobilizar oponentes e desferir golpes híbridos devastadores.
- **Equipamentos Permitidos (NPCs/Inimigos):**
    - **Armas:** Espadas, maças, martelos de guerra, lanças e bestas.
    - **Escudos:** Permitidos (leves e pesados).
    - **Armaduras:** Armaduras leves e pesadas.
- **Tabela de Progressão de Atributos (Aprovada):**

| Nível | Orçamento `MOD` | `PV-Base` | `Mana-Base` | `FOR` | `AGI` | `INT` | `VIT` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **0** | 10 | **60** | **20** | **50** | **20** | **40** | **30** |
| **10** | 15 | **85** | **30** | **70** | **30** | **60** | **30** |
| **20** | 21 | **115** | **42** | **100** | **40** | **80** | **30** |
| **30** | 27 | **145** | **54** | **130** | **50** | **100** | **30** |
| **40** | 34 | **180** | **68** | **160** | **60** | **120** | **40** |
| **50** | 42 | **220** | **84** | **190** | **70** | **150** | **50** |
| **60** | 50 | **260** | **100** | **230** | **80** | **170** | **60** |
- **Habilidades/Milagres de Classe (Aprovadas — Teto Comum):**
    - **Lâmina da Sentença** (`hab_lamina_sentenca`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 1 | Custo: 14 Mana | Conjuração: Instantânea | Recarga: 2 turnos | Alcance: Corpo a corpo ou Médio (1 alvo)*: `Ataque: +18`. Projeta um corte condensado de energia sagrada pela arma capaz de atravessar escudos e barreiras mágicas.
    - **Correntes de Contenção** (`hab_correntes_contencao`) — *Ativa (Milagre/Controle) | Desbloqueio: Nv. 15 | Custo: 16 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Médio (1 alvo) | Duração: 1 turno*: Manifesta elos luminosos que prendem o alvo no lugar, imobilizando-o até o próximo turno e concedendo `Defesa: +20` ao Inquisidor.
    - **Ruptura de Barreira** (`hab_ruptura_barreira`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 30 | Custo: 20 Mana | Conjuração: Instantânea | Recarga: 3 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +22`. Golpe penetrante projetado para dissipar escudos mágicos ou buffs defensivos ativos no alvo no momento do impacto.
    - **Zelo do Carrasco** (`hab_zelo_carrasco`) — *Passiva | Desbloqueio: Nv. 45 | Permanente*: Todos os ataques e habilidades do Inquisidor recebem `Ataque: +4` adicional.
    - **Execução do Veredito Final** (`hab_execucao_veredito_final`) — *Ativa (Combate/Milagre) | Desbloqueio: Nv. 60 | Custo: 28 Mana | Conjuração: Instantânea | Recarga: 4 turnos | Alcance: Corpo a corpo (1 alvo)*: `Ataque: +27`. Golpe supremo que concentra força física e poder sagrado em um único ponto, capaz de partir fortificações e pulverizar armaduras pesadas.