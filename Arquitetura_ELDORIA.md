# Arquitetura_ELDORIA.md

**Versão:** 2.8
**Gênero:** LitRPG / Fantasia Medieval
**Revisão:** sincronização dos módulos atuais, referência correta ao esquema de personagens e definição de progressão independente por classe.

## 1. Arquivos oficiais do projeto

### Documentos centrais

1. `Arquitetura_ELDORIA.md` — protocolo, estrutura documental e regras de modelagem.
2. `regras_sistema.md` — mecânicas, fórmulas, combate, perfis de PV-Base, Mana-Base, produção e itens.
3. `esquema_estado_dos_personagens_eldoria_2_0.json` — esquema estrutural do estado mecânico dos personagens.

### Catálogo e mundo

1. `lore_racas_mundo.md` — raças aprovadas, biologia e diretrizes estruturais do mundo.
2. `indice_geral_classes.md` — mapa de localização e inventário de classes por módulo.
3. `classes_arvore1_combate.md` — Árvore 1: Combate.
4. `classes_arvore2_magia.md` — Árvore 2: Magia.
5. `classes_arvore3_religiosa.md` — Árvore 3: Religiosa.
6. `classes_arvore4_ladinagem.md` — Árvore 4: Ladinagem.
7. `classes_arvore5_criminosa.md` — Árvore 5: Criminosa.
8. `classes_arvore6_nobreza.md` — Árvore 6: Nobreza.
9. `classes_arvore7_demoniaca.md` — Árvore 7: Demoníaca.
10. `classes_arvore8_profissoes.md` — Árvore 8: Profissões.

### Narrativa

- `lore_personagens.md` — biografias e informações narrativas de personagens relevantes.
- `capitulo_XX.md` — capítulos narrativos, criados conforme o avanço da história.

**Nota de inventário:** esta lista reflete os nomes encontrados na Biblioteca durante a revisão. A existência de um módulo não significa, por si só, que todas as suas classes estejam concluídas ou auditadas. Classes raciais e raras não foram identificadas como módulo separado no inventário atual; não presumir arquivo próprio até sua criação e aprovação.

## 2. Soberania e hierarquia documental

- `Arquitetura_ELDORIA.md` governa o protocolo de trabalho, a estrutura dos documentos e a separação de responsabilidades.
- `regras_sistema.md` é a fonte normativa das mecânicas globais, inclusive a matriz canônica de PV-Base.
- `esquema_estado_dos_personagens_eldoria_2_0.json` define a estrutura válida dos dados dos personagens.
- Cada arquivo `classes_arvore*.md` é a fonte de suas fichas, progressões, habilidades e restrições específicas.
- `indice_geral_classes.md` é um índice de navegação e inventário. Não substitui as fichas nem cria regras mecânicas próprias.
- `lore_racas_mundo.md` é a fonte de referência para raças e diretrizes biológicas/culturais aprovadas.
- Em caso de divergência, prevalece a fonte normativa correspondente ao domínio. Divergências entre fontes normativas devem ser registradas e submetidas ao autor; a IA não deve escolher silenciosamente.

Nenhum dado de projetos antigos, rascunhos descartados ou fontes externas deve ser incorporado como cânone sem aprovação expressa.

## 3. Responsabilidades por formato

| Formato | Arquivos | Responsabilidade |
| --- | --- | --- |
| Markdown (`.md`) | Arquitetura, regras, lore, índice, árvores e capítulos | Regras, fichas, descrições, navegação e narrativa |
| JSON (`.json`) | `esquema_estado_dos_personagens_eldoria_2_0.json` e arquivos de estado que sigam o esquema | Estrutura e dados mecânicos estruturados |

### Complementaridade sem duplicação

- Biografia, personalidade e contexto narrativo ficam nos documentos Markdown.
- Números, atributos, estado atual, habilidades aprendidas, inventário e posses ficam nos dados estruturados.
- Capítulos não devem manter fichas mecânicas ou inventários paralelos, salvo telas de status intencionais que reproduzam exatamente os dados canônicos.
- JSON não deve conter biografias ou parágrafos narrativos extensos.

## 4. Protocolo de operação com a IA

### Entrada — início ou continuidade

1. Ler `Arquitetura_ELDORIA.md`, `regras_sistema.md` e `esquema_estado_dos_personagens_eldoria_2_0.json`.
2. Consultar `indice_geral_classes.md` apenas como mapa de localização; confirmar os dados no módulo da árvore pertinente.
3. Consultar somente os módulos de classes necessários à tarefa.
4. Em tarefas envolvendo raças ou construção do mundo, consultar `lore_racas_mundo.md`.
5. Identificar decisões aprovadas, divergências, pendências e estado real dos documentos antes de propor alterações.
6. Diante de lacuna ou conflito não resolvido, declarar o problema e solicitar definição ao autor. Não inventar regras, valores ou conteúdo canônico.

### Saída — encerramento da tarefa

1. Quando houver alteração documental, gerar arquivos completos para download.
2. Entregar somente os documentos efetivamente alterados.
3. Preservar integralmente o conteúdo não afetado.
4. Validar JSON atualizado quanto à sintaxe e à integridade dos registros.
5. Resumir exatamente o que mudou e apontar pendências.
6. Não afirmar que um documento da Biblioteca foi substituído quando a operação disponível tiver criado apenas uma cópia externa ou um novo arquivo.

## 5. Regras confirmadas de modelagem

### 5.1. Personagens, raças e classes

- Cada personagem possui ID exclusivo.
- O registro de estado guarda apenas o estado atual; não manter snapshots ou logs históricos.
- Todo personagem possui exatamente uma raça vinculada a `lore_racas_mundo.md`.
- `FOR`, `AGI`, `INT`, `VIT`, `Rank` e `Nível` pertencem à progressão da classe, não a um nível global do personagem.
- Personagens comuns possuem uma classe ativa por vez. Protagonistas (`"protagonista": true`) podem manter múltiplas classes simultâneas, cada uma com progressão independente.
- Habilidades aprendidas pertencem à pessoa, permanecem disponíveis após mudança de classe e preservam `classe_origem_id`.
- NPCs importantes podem usar registro enxuto, respeitando as restrições de equipamento de sua ficha.

### 5.2. Progressão independente por classe — decisão aprovada

- Cada classe possui uma progressão própria do nível 0 ao 60.
- O nível não é acumulado entre classes. Ao iniciar outra classe, utiliza-se o nível correspondente àquela progressão, sem transportar o nível numérico da classe anterior.
- O Rank identifica o patamar da classe: **Básico, Inicial, Intermediário ou Avançado**. Não representa faixas globais de nível do personagem.
- As fichas declaram seu patamar e sua própria tabela de progressão.
- A progressão de uma classe não altera automaticamente o nível ou os atributos de outra classe.
- Não somar níveis nem orçamentos de MOD de classes diferentes.
- Esta definição não autoriza recalcular ou alterar tabelas numéricas já aprovadas. Mudanças em valores de MOD, atributos, PV-Base ou Mana-Base exigem decisão específica do autor.

### 5.3. PV-Base

- Toda classe declara perfil (`Robusto`, `Equilibrado` ou `Frágil`) e patamar (`Básico`, `Inicial`, `Intermediário` ou `Avançado`).
- O PV-Base é calculado pela matriz de `regras_sistema.md`, seção 2.1, considerando o nível de 0 a 60 daquela classe.
- `regras_sistema.md` é a fonte normativa da matriz. As fichas devem reproduzir os valores correspondentes.
- Em personagens com múltiplas classes simultâneas, cada progressão utiliza sua própria combinação de perfil, patamar e nível. PV-Base de classes diferentes não é somado automaticamente.
- Exceções exigem aprovação expressa do autor.

### 5.4. Inventário e equipamentos

- Itens idênticos são agrupados em uma entrada com `quantidade`; variantes materiais, propriedades, estado ou encantamento distintos possuem IDs próprios.
- Não utilizar raridade mecânica ou peso/carga em quilos, salvo decisão futura expressa.
- Transferências, consumo e descarte atualizam diretamente a quantidade; pilhas com quantidade zero são removidas.
- Equipamentos de protagonistas usam quatro slots fixos: `arma`, `escudo`, `conjunto_roupas` e `conjunto_armadura`.
- Todo item equipado deve existir no inventário; conjuntos completos são um item; itens quebrados não podem ser equipados.

### 5.5. Mundo, vínculos e conhecimento

- Não criar cadastro geográfico ou cronologia global sem aprovação; registrar `localizacao_atual` no personagem.
- Vínculos entre personagens são direcionais. Relações entre organizações podem ser simétricas ou direcionais.
- Conhecimentos e segredos podem registrar grau de revelação (`completo`, `parcial`, `nao_narrado`) e estado por agente (`conhecido`, `desconhecido`, `secreto`).

## 6. Controle de alterações

Toda alteração deve identificar:

- arquivo e versão de origem;
- seções modificadas;
- conteúdo preservado;
- regras e decisões que fundamentaram a mudança;
- divergências remanescentes;
- se o arquivo foi apenas gerado para download ou efetivamente sincronizado na Biblioteca.