# regras_sistema.md

**Versão:** 1.4
**Índice Mestre:** `indice_geral_classes.md`
**Revisão:** padronização de Ataque/Defesa, fórmulas de magia e cura, nomenclatura dos Ranks e progressão de Mana-Base por patamar.
**Preservação:** matrizes e valores numéricos de PV-Base, Mana-Base e produção mantidos.

---

## 1. Estrutura de Ranks e Orçamento de Atributos (`MOD`)

### 1.1. Progressão independente por classe

- Cada classe possui progressão própria do **nível 0 ao nível 60**.
- O nível é local à progressão da classe; não existe nível global acumulado pela soma dos níveis de classes anteriores ou simultâneas.
- Ao iniciar uma nova classe, considera-se a progressão própria dessa classe. O nível alcançado em outra classe não é transferido.
- A nomenclatura canônica de Rank é, nesta ordem: **Básico, Inicial, Intermediário e Avançado**. Esses são os únicos valores válidos para as classes comuns e devem ser escritos exatamente assim, inclusive no JSON.
- O Rank identifica o patamar evolutivo da classe; não representa uma faixa de nível global. Cada Rank utiliza a progressão própria da classe, do nível 0 ao 60.
- Portanto, uma classe de Rank Intermediário ou Avançado também progride do nível 0 ao 60. O Rank não significa nível global 61–120 ou 121–180.
- O orçamento de `MOD` é o indicado na tabela aprovada da própria classe. Não somar orçamentos de classes diferentes.
- As tabelas aprovadas das fichas permanecem inalteradas por esta revisão.

### 1.2. Classes raras e raciais

A versão anterior mencionava Rank Épico para classes raras e raciais, mas não há, no conjunto atual de regras e na matriz de PV-Base, definição completa de patamar, progressão e orçamento para essa categoria. Não converter automaticamente essa referência em uma quinta faixa de nível. A definição mecânica das classes raras e raciais permanece pendente de especificação e aprovação.

### 1.3. Conversão física

- `1 ponto de FOR = 5 kg` de capacidade de carga/força aplicada.

---

## 2. Perfis de `PV-Base` e `Mana-Base`

### 2.1. Matriz canônica de `PV-Base`

Toda classe possui um perfil de `PV-Base` — **Robusto**, **Equilibrado** ou **Frágil** — e um patamar de evolução — **Básico**, **Inicial**, **Intermediário** ou **Avançado**. O `PV-Base` é determinado pelo cruzamento do perfil, do patamar da classe e do nível atual dentro daquela classe.

Os valores abaixo são a matriz canônica. Cada sequência apresenta os valores nos níveis `0`, `10`, `20`, `30`, `40`, `50` e `60`, respectivamente.

| Perfil Robusto | Básico | Inicial | Intermediário | Avançado |
| --- | --- | --- | --- | --- |
| Nível 0 | 10 | 20 | 35 | 60 |
| Nível 10 | 15 | 30 | 50 | 90 |
| Nível 20 | 20 | 40 | 70 | 120 |
| Nível 30 | 30 | 55 | 90 | 150 |
| Nível 40 | 40 | 70 | 115 | 180 |
| Nível 50 | 55 | 90 | 140 | 220 |
| Nível 60 | 70 | 110 | 170 | 260 |

| Perfil Equilibrado | Básico | Inicial | Intermediário | Avançado |
| --- | --- | --- | --- | --- |
| Nível 0 | 8 | 16 | 28 | 48 |
| Nível 10 | 12 | 24 | 40 | 68 |
| Nível 20 | 16 | 32 | 56 | 92 |
| Nível 30 | 24 | 44 | 72 | 116 |
| Nível 40 | 32 | 56 | 92 | 144 |
| Nível 50 | 44 | 72 | 112 | 176 |
| Nível 60 | 56 | 88 | 136 | 208 |

| Perfil Frágil | Básico | Inicial | Intermediário | Avançado |
| --- | --- | --- | --- | --- |
| Nível 0 | 6 | 12 | 21 | 36 |
| Nível 10 | 9 | 18 | 30 | 51 |
| Nível 20 | 12 | 24 | 42 | 69 |
| Nível 30 | 18 | 33 | 54 | 87 |
| Nível 40 | 24 | 42 | 69 | 108 |
| Nível 50 | 33 | 54 | 84 | 132 |
| Nível 60 | 42 | 66 | 102 | 156 |

**Regras de aplicação:**

- O perfil e o patamar de cada classe devem ser declarados em sua ficha.
- A ficha da classe deve reproduzir os valores correspondentes desta matriz, sem criar uma escala paralela.
- O nível considerado é o nível atual naquela progressão de classe, de `0` a `60`.
- Em personagens com múltiplas classes simultâneas, cada progressão utiliza o `PV-Base` correspondente ao seu próprio perfil, patamar e nível. Os valores de `PV-Base` das classes não são somados automaticamente.
- Qualquer exceção à matriz exige definição e aprovação expressas do autor.

### 2.2. Escala padrão de `Mana-Base`

A `Mana-Base` segue uma escala própria para cada patamar de Rank. Os valores abaixo correspondem aos níveis `0`, `10`, `20`, `30`, `40`, `50` e `60`, nessa ordem. A tabela formaliza os valores já utilizados nas progressões aprovadas das sete árvores; não autoriza recalcular ou alterar valores individuais.

| Rank | Nv. 0 | Nv. 10 | Nv. 20 | Nv. 30 | Nv. 40 | Nv. 50 | Nv. 60 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Básico | 5 | 5 | 5 | 8 | 12 | 18 | 24 |
| Inicial | 5 | 8 | 12 | 18 | 24 | 32 | 40 |
| Intermediário | 10 | 16 | 24 | 32 | 42 | 52 | 64 |
| Avançado | 20 | 30 | 42 | 54 | 68 | 84 | 100 |
- A ficha deve usar a sequência correspondente ao Rank declarado.
- Em personagens com múltiplas classes, cada classe utiliza sua própria sequência de `Mana-Base`, conforme seu Rank e nível; não somar automaticamente valores de classes diferentes.

---

## 3. Cálculo Simplificado de Combate e Descanso

- **Dano Final:** `Ataque Total - Defesa Aplicável`.
    - Resultado `<= 0`: Nenhum dano causado.
    - Resultado `> 0`: Dano efetivo aplicado, com liberdade narrativa proporcional à margem obtida.
- **Recuperação de Descanso Curto:** Restaura `25%` de `PV` e `Mana` (sujeito a modificadores de habilidades passivas).

---

## 4. Regras de Habilidades de Classe

### 4.1. Fórmulas de magia e cura

- **Ataque mágico:** `Ataque Mágico Total = MOD_INT + MOD_ARMA + MOD_HABILIDADE`.
- **Cura:** `Cura Total = MOD_INT + MOD_ARMA + MOD_HABILIDADE`. O resultado representa a quantidade de `PV` restaurada.
- Em ambas as fórmulas, `MOD_HABILIDADE` corresponde ao valor numérico declarado na habilidade — `Ataque: +X` para magia ofensiva ou `Cura: +X` para cura. Esse valor entra como o terceiro termo da soma e não deve ser somado novamente fora da fórmula.
- Exemplo de magia ofensiva: `30 MOD_INT + 15 MOD_ARMA + 40 MOD_HABILIDADE = 85`. O bônus declarado `Ataque: +40` identifica somente o termo `MOD_HABILIDADE`; o total da fórmula é `85`.
- A cura é um resultado de restauração de `PV`, não um terceiro atributo ou modificador de combate. Os modificadores numéricos de combate das habilidades continuam restritos a `Ataque`, `Defesa` ou ambos.
- Efeitos de controle — como atordoar, imobilizar, prender ou interromper movimentos — permanecem narrativos e não acrescentam penalidades mecânicas além dos valores explícitos de `Ataque` ou `Defesa`.

### 4.2. Utilidade contínua

- **Utilidade Contínua:** Habilidades passivas permanecem úteis e escaláveis ao longo de toda a árvore evolutiva da classe.

---

## 5. Economia, Produção e Itens do Sistema

### 5.1. Geologia de Mana de Eldoria (Pepitas Sólidas)

- Devido à alta saturação de mana ambiental em Eldoria, **não existem veios minerais contínuos nem minério em pó natural**.
- Toda concentração mineral no subsolo condensa-se naturalmente em **pepitas sólidas** (comuns ou mágicas) incrustadas na rocha matriz.

### 5.2. Reconhecimento Oficial de Itens pelo Sistema

- **Itens Reconhecidos pelo Sistema:** Apenas equipamentos produzidos por **Ferreiros** (*Forja do Sistema*) e vestimentas produzidas por **Alfaiates** (*Costura do Sistema*) recebem registro oficial do Sistema, atributos mensuráveis e podem ser avaliados pela habilidade **`Identificar`**.
- **Fabricação Artesanal Comum:** Indivíduos sem essas classes podem fabricar objetos utilitários manuais (pregos, colheres, roupas comuns) usando ferramentas e forjas tradicionais, mas tais objetos **não são reconhecidos como itens pelo Sistema**.

### 5.3. Fluxo das Cadeias de Produção

1. **Cadeia Metalúrgica e de Equipamentos:**
    - **Minerador** extrai **pepitas brutas** sem fraturar a matriz → **Alquimista** realiza a **purificação das pepitas** e a **fusão de ligas metálicas** (nunca produz poções) → **Ferreiro** molda as ligas ou materiais de monstros pela imaginação e mana (sem precisar de forja física ou ferramentas) em armas, escudos e armaduras reconhecidos pelo Sistema.
2. **Cadeia Botânica e de Consumíveis:**
    - **Forrageador** coleta ervas, fungos e ingredientes sensíveis sem danificar suas propriedades → **Herbalista** processa e mistura os insumos para produzir **poções, pomadas, pós, antídotos e bombas de fumaça**.
3. **Cadeia Têxtil:**
    - **Forrageador / Fazendeiro** obtêm fibras e materiais orgânicos → **Alfaiate** confecciona roupas comuns ou utiliza a *Costura do Sistema* para gerar vestes reconhecidas oficialmente.
4. **Suporte Clínico e Encantamento:**
    - **Encantador** infunde mana e runas em itens reconhecidos pelo Sistema (`MOD_Arma` ou `Defesa`).
    - **Médico de Combate** realiza diagnóstico instantâneo por toque, leitura anatômica completa (indicando exatamente qual poção, item ou magia aplicar) e ataques cirúrgicos em pontos fracos, sem possuir cura direta.

### 5.4. Exclusividade de Coleta de Recursos Excepcionais

- Recursos mágicos de alto grau exigem a habilidade de coleta específica da classe correspondente:
    - **Pepitas e cristais mágicos excepcionais:** Exigem **Minerador** (estilhaçam ou tornam-se inertes nas mãos de outras classes).
    - **Madeiras de árvores mágicas especiais:** Exigem **Lenhador** para corte e trabalho inicial.
    - **Ervas e ingredientes botânicos excepcionais:** Exigem **Forrageador** para extração intacta.