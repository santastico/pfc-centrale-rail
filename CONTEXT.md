# Contexto Técnico do Projeto (`CONTEXT.md`)

Este documento consolida as premissas de engenharia, o dicionário único de variáveis padrão das 3 linhas ferroviárias, as decisões metodológicas vigentes e as regras estruturais deste repositório para orientar todas as sessões futuras de desenvolvimento e documentação do PFC.

---

## 1. Identificação e Premissas do Projeto

- **Título:** Automação de Sistemas Ferroviários via Modelos Tropicais Lineares: Estudo e Implementação em Maquete Didática
- **Curso / Instituição:** Engenharia de Controle e Automação — Universidade Federal de Minas Gerais (UFMG), no laboratório LOPAC (DEE)
- **Instituição Parceira:** École Centrale de Lille (França) — laboratório CRIStAL (UMR CNRS)
- **Discente:** Gabriel Santos Pereira
- **Orientação:** Prof. Carlos Andrey Maia (Orientador — UFMG) e Prof. Guilherme Espindola-Winck (Supervisor — École Centrale de Lille)
- **Objetivo Geral:** Preencher a lacuna didática entre a teoria de Sistemas a Eventos Discretos (Redes de Petri e Álgebra Tropical / Max-Plus) e o embarque industrial real (linguagens IEC 61131-3: SFC/Grafcet e ST em CLP Schneider Electric) sobre a maquete ferroviária didática *Centrale Rail*.
- **Logística de Cooperação:** Modelagem, síntese de controle, simulação e programação do CLP desenvolvidos no Brasil (UFMG/LOPAC); embarque físico e emulação remota na maquete *Centrale Rail* conduzidos na França (CRIStAL).

### 1.1 Mapeamento de I/O e Restrições Físicas da Maquete (*Centrale Rail*)

Consolidado em `relatorios/relatorio_parcial_2.tex`:

| Classe | Identificadores | Natureza | Interface / Comportamento |
| :--- | :--- | :--- | :--- |
| **Sensores de posição** | `c0` a `c69` (números azuis na planta) | Entrada ao CLP | Sinal booleano de presença física da composição em ponto específico da via. |
| **Trechos padrão** | `Tx` (verde, ex.: `T25`, `T27`, `T28`, `T29`) | Saída do CLP | Alimentação liga/desliga; movimentação contínua no sentido de entrada. |
| **Trechos de reversão** | `TIx` (marrom, ex.: `TI06`, `TI07`, `TI09`, `TI10`) | Saída do CLP | Comandos direcionais `TIx_F` (*Forward*), `TIx_B` (*Backward*) ou desligado; permitem reversão de marcha. |
| **Bifurcações simples** | `Ax` (vermelho, `A0` a `A15`) | Saída do CLP | Comutação individual em posição direta (`d`) ou desvio (`b`) — ex.: `A9d` / `A9b`. |
| **Pares de bifurcação** | `PAx` (vermelho aos pares, `PA0` a `PA3`) | Saída do CLP | Comando único com acionamento mecânico solidário entre as duas chaves do par (`d` ou `b`). |
| **Junções de cruzamento** | `TJx` (vermelho, `TJ0` a `TJ3`) | Saída do CLP | Alinhamento de cruzamento em posição direta (`d`) ou desvio (`b`) — ex.: `TJ3d` / `TJ3b`. |

**Restrições de hardware obrigatórias (para etapas posteriores de síntese e CLP):**
- É proibido o acionamento simultâneo de múltiplas seções de tração (`Tx` e `TIx`).
- Toda comutação mecânica de chaves (`Ax`, `PAx`, `TJx`) impõe atraso físico que deve ser respeitado pelo controlador.

---

## 2. Definição Formal do Problema das 3 Cidades e das 3 Linhas

Recorte topológico definido em `relatorios/relatorio_parcial_2.tex` (`figuras_relatorio2/recorte_estudo.jpeg`):

### 2.1 Localidades (Cidades e Estações)
- **Cidade A:** `TI06` (estação de passageiros) e `TI07` (terminal de cargas).
- **Cidade B:** `TI09` (pátio ferroviário de cargas) e `TI10` (estação central de passageiros e ponto de transbordo).
- **Cidade S:** `T25` (estação regional de passageiros).

### 2.2 As 3 Linhas Bidirecionais

1. **Linha 1 — Linha de Carga (`TI07` $\leftrightarrow$ `TI09`):**
   - **Percurso físico:** `TI07` $\leftrightarrow$ ramal carga A (`c41–A10–c42`) $\leftrightarrow$ via única (`A9–c39–A8–c32–A7–c33–A11`) $\leftrightarrow$ nó superior de `PA3` $\leftrightarrow$ via paralela interna de carga (`c48–T27–c51–T28–c55–A13–c54`) $\leftrightarrow$ `TI09`.
2. **Linha 2 — Linha Interurbana de Passageiros (`TI06` $\leftrightarrow$ `TI10`):**
   - **Percurso físico:** `TI06` $\leftrightarrow$ ramal passageiros A (`c38`) $\leftrightarrow$ via única (`A9–c39–A8–c32–A7–c33–A11`) $\leftrightarrow$ par acoplado `PA3` (nó superior – `c68` – nó inferior) $\leftrightarrow$ corredor de passageiros B (`c61–T29–c60–TJ3–c59`) $\leftrightarrow$ `TI10`.
3. **Linha 3 — Linha Regional de Passageiros (`TI10` $\leftrightarrow$ `T25`):**
   - **Percurso físico:** `TI10` $\leftrightarrow$ corredor de passageiros B (`c59–TJ3–c60–T29–c61`) $\leftrightarrow$ nó inferior de `PA3` $\leftrightarrow$ ramal regional S (`c56`) $\leftrightarrow$ `T25`.
   - **Restrição topológica:** Devido à disposição das chaves em `PA3`, **não existe ligação direta operável entre a Cidade S (`T25`) e a Cidade A (`TI06`/`TI07`)** neste plano de vias; passageiros oriundos de `T25` com destino à Cidade A realizam transbordo obrigatório em `TI10`.

---

## 3. Decisões Metodológicas — Relatório Parcial 3 (Foco Atual)

- **Arquitetura de modelagem:** Modelar **3 Redes de Petri separadas** (uma rede para cada linha: Carga, Interurbana e Regional), e **NÃO** uma única rede acoplada.
- **Nível de abstração:** Modelagem macro em nível supervisório — **sem equações tropicais (Max-Plus)** e **sem tempos numéricos fixos** nesta etapa.
- **Estratégia visual e analítica:** Utilizar um **dicionário único de variáveis padrão** para os lugares (estações e trechos de via) e **temporizações parametrizadas** (`T_est_XX`, `T_tr_YY`). A repetição explícita dos mesmos identificadores de lugares em redes distintas evidencia diretamente os pontos críticos de compartilhamento e disputa de recursos.
- **Fora do escopo do Relatório 3 (etapa seguinte):** Regras de prioridade, lugares de exclusão mútua/semaforização global, intertravamento entre redes, definição de valores numéricos experimentais e formulação algébrica Max-Plus.

---

## 4. Dicionário Único de Variáveis Padrão das 3 Linhas

### 4.1 Lugares Compartilhados (Pontos Críticos)

Estes identificadores **devem ser repetidos exatamente com a mesma nomenclatura** em todas as Redes de Petri que utilizam o respectivo recurso, destacando visualmente o acoplamento implícito entre linhas:

| Variável Padrão | Tipo | Correspondência Física na Maquete | Linhas que Compartilham | Conflito Evidenciado |
| :--- | :--- | :--- | :--- | :--- |
| `P_VU` | Trecho crítico | Via única `A9–A8–A7–A11` (sensores `c39`, `c32`, `c33`) | Linha 1 (Carga), Linha 2 (Interurbana) | Colisão frontal ou *deadlock* no gargalo de via única A–B. |
| `P_PA3` | Região crítica | Par de bifurcações acopladas `PA3` (nó superior, ligação `c68` e nó inferior) | Linha 1 (Carga), Linha 2 (Interurbana), Linha 3 (Regional) | Acoplamento mecânico solidário entre as duas chaves do par em rotas concorrentes. |
| `P_COR_B` | Trecho crítico | Corredor de passageiros da Cidade B: `T29–TJ3` (sensores `c59`, `c60`, `c61`) | Linha 2 (Interurbana), Linha 3 (Regional) | Concorrência bidirecional no acesso à estação `TI10`. |
| `P_TI10` | Estação compartilhada | Estação central de passageiros da Cidade B (`TI10`) | Linha 2 (Interurbana), Linha 3 (Regional) | Ocupação de plataforma única e sincronização de transbordo S $\leftrightarrow$ B $\leftrightarrow$ A. |

### 4.2 Lugares Dedicados (Exclusivos por Linha)

Seguem a mesma convenção de prefixo `P_` para manter uniformidade lexical entre as três redes (no nível macro supervisório, os ramais curtos de entrada às estações terminais são agregados às próprias estações, totalizando 9 variáveis padrão):

| Variável Padrão | Tipo | Correspondência Física na Maquete | Linha Exclusiva |
| :--- | :--- | :--- | :--- |
| `P_TI07` | Estação | Terminal de cargas da Cidade A (`TI07`, incluindo acesso `c41–A10–c42` até `A9`) | Linha 1 (Carga) |
| `P_VIA_C` | Corredor dedicado | Via paralela interna de carga (`T27–T28–A13`, sensores `c48`, `c51`, `c55`, `c54`) | Linha 1 (Carga) |
| `P_TI09` | Estação | Pátio ferroviário de cargas da Cidade B (`TI09`) | Linha 1 (Carga) |
| `P_TI06` | Estação | Estação de passageiros da Cidade A (`TI06`, incluindo acesso `c38` até `A9`) | Linha 2 (Interurbana) |
| `P_T25` | Estação | Estação regional de passageiros da Cidade S (`T25`, incluindo acesso `c56` até nó inferior de `PA3`) | Linha 3 (Regional) |

> **Convenção bidirecional adotada (Ida e Volta sem conflito falso):** Cada Rede de Petri é desenhada como um ciclo horizontal fechado — **Ida** na faixa superior (esquerda $\rightarrow$ direita, rumo à Cidade B) e **Volta** na faixa inferior (direita $\rightarrow$ esquerda, retornando à origem). Para trechos percorridos nos dois sentidos na mesma linha, usa-se a **mesma variável base** com indicação de sentido:
> - Linha 1 (Carga, 1 ficha em `P_TI07`, transições `t_{C1}`–`t_{C8}`): `P_VU (A->B)` / `P_VU (B->A)`, `P_PA3 (A->B)` / `P_PA3 (B->A)`, `P_VIA_C (A->B)` / `P_VIA_C (B->A)`.
> - Linha 2 (Interurbana, 1 ficha em `P_TI06`, transições `t_{I1}`–`t_{I8}`): `P_VU (A->B)` / `P_VU (B->A)`, `P_PA3 (A->B)` / `P_PA3 (B->A)`, `P_COR_B (A->B)` / `P_COR_B (B->A)`.
> - Linha 3 (Regional, 1 ficha em `P_T25`, transições `t_{R1}`–`t_{R6}`): `P_PA3 (S->B)` / `P_PA3 (B->S)`, `P_COR_B (S->B)` / `P_COR_B (B->S)`.
>
> Assim, cada rede isolada mantém a estrutura de **Grafo de Eventos Temporizado (GET)** (1 arco de entrada e 1 arco de saída por lugar), compatível com a futura tradução para Álgebra Tropical Linear (Max-Plus).

### 4.3 Temporizações Parametrizadas (Sem Valores Numéricos Fixos)

As durações de espera em estação e de travessia de trechos são representadas simbolicamente (redes P-temporizadas):

- **Esperas em estação (`T_est_XX`):** tempo de parada, embarque/desembarque, carga/descarga, transbordo ou reversão de marcha.
  - `T_est_TI07`, `T_est_TI09` (Linha 1 — Carga)
  - `T_est_TI06`, `T_est_TI10` (Linha 2 — Interurbana)
  - `T_est_TI10`, `T_est_T25` (Linha 3 — Regional)
- **Travessias de trechos e comutações (`T_tr_YY`):** tempo de percurso no bloco e/ou manobra na seção.
  - Compartilhados: `T_tr_VU`, `T_tr_PA3`, `T_tr_COR_B`
  - Dedicado: `T_tr_VIA_C`

### 4.4 Convenção Visual dos Diagramas (`relatorios/tikz/`)

- `relatorios/tikz/rede_carga.tex` — Linha de Carga (`TI07 <-> TI09`), 1 ficha inicial em `P_TI07`.
- `relatorios/tikz/rede_interurbana.tex` — Linha Interurbana (`TI06 <-> TI10`), 1 ficha inicial em `P_TI06`.
- `relatorios/tikz/rede_regional.tex` — Linha Regional (`TI10 <-> T25`), 1 ficha inicial em `P_T25`.
- **Estilo visual:** Lugares exclusivos (`P_TI06`, `P_TI07`, `P_TI09`, `P_T25`, `P_VIA_C`) em cinza claro com borda preta; lugares compartilhados (`P_VU`, `P_PA3`, `P_COR_B`, `P_TI10`) em vermelho/salmão claro (`red!14`) com borda vermelha espessa (`red!75!black`); legenda compacta embutida na base de cada diagrama.

### 4.5 Matriz Resumo de Compartilhamento (Recurso × Linha)

| Recurso Compartilhado | Linha 1 (Carga `TI07` $\leftrightarrow$ `TI09`) | Linha 2 (Interurbana `TI06` $\leftrightarrow$ `TI10`) | Linha 3 (Regional `TI10` $\leftrightarrow$ `T25`) |
| :--- | :---: | :---: | :---: |
| `P_VU` (`A9–A8–A7–A11`) | Sim | Sim | Não |
| `P_PA3` (par `PA3`) | Sim (nó superior) | Sim (nó superior e inferior) | Sim (nó inferior) |
| `P_COR_B` (`T29–TJ3`) | Não | Sim | Sim |
| `P_TI10` (estação `TI10`) | Não | Sim | Sim |

---

## 5. Regra Estrita de Preservação do Overleaf

A pasta `relatorios/` espelha diretamente o projeto do Overleaf.

**Arquivos e subpastas protegidos em `relatorios/`:**
- `relatorios/bibliografia.bib`
- `relatorios/proposta.tex`
- `relatorios/relatorio_parcial_1.tex`
- `relatorios/relatorio_parcial_2.tex`
- `relatorios/figuras_proposta/`
- `relatorios/figuras_relatorio1/`
- `relatorios/figuras_relatorio2/`

**Regras obrigatórias:**
1. **NÃO mover**, **NÃO renomear** e **NÃO alterar a hierarquia** de nenhum dos arquivos ou subpastas listados acima dentro de `relatorios/`. Todos os caminhos relativos de `\includegraphics` (ex.: `figuras_relatorio1/centrale_railway`, `figuras_relatorio2/recorte_estudo`) e `\bibliography{bibliografia.bib}` dependem exatamente dessa estrutura.
2. **Convenção para o Relatório Parcial 3 (e futuros relatórios):**
   - Arquivo principal: `relatorios/relatorio_parcial_3.tex`
   - Figuras raster: `relatorios/figuras_relatorio3/`
   - Diagramas vetoriais TikZ: `relatorios/tikz/` (incluídos com caminho relativo a partir de `relatorios/`, ex.: `\input{tikz/...}`).

---

## 6. Padrão LaTeX Verificado (`relatorio_parcial_2.tex`)

Os relatórios existentes (`proposta.tex`, `relatorio_parcial_1.tex` e `relatorio_parcial_2.tex`) adotam exatamente o mesmo preâmbulo e estilo de capa:

```latex
\documentclass[12pt]{article}
\usepackage[utf8]{inputenc}
\usepackage[brazilian]{babel}
\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{geometry}
\usepackage{float}
\usepackage[hidelinks]{hyperref}
\usepackage{bookmark}
\geometry{a4paper, margin=2.5cm}
```

- **Estrutura inicial:** `\begin{titlepage}` (cabeçalho UFMG / Engenharia de Controle e Automação, título `\Huge\bfseries`, aluno, orientador, supervisor, rodapé com cidade e mês/ano), seguida de `\pagenumbering{gobble}`, `\tableofcontents`, `\newpage`, `\pagenumbering{arabic}` e `\setcounter{page}{1}`.
- **Previsão para o Relatório Parcial 3:** Herdar integralmente esse preâmbulo e capa, acrescentando apenas os pacotes necessários para os diagramas das Redes de Petri em `relatorios/tikz/` (como `tikz` com bibliotecas `petri`, `positioning`, `arrows.meta`, `fit`, `backgrounds` e `xcolor`, além de `array`/`tabularx` se útil para o dicionário de variáveis).
