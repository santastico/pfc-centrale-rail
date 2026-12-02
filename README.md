# Automação de Sistemas Ferroviários via Modelos Tropicais Lineares

Repositório oficial do Projeto Final de Curso (PFC) em **Engenharia de Controle e Automação** pela **Universidade Federal de Minas Gerais (UFMG)**, em cooperação internacional com a **École Centrale de Lille** (França).

- **Título:** Automação de Sistemas Ferroviários via Modelos Tropicais Lineares: Estudo e Implementação em Maquete Didática
- **Discente:** Gabriel Santos Pereira
- **Orientador (UFMG / LOPAC-DEE):** Prof. Carlos Andrey Maia
- **Supervisor (École Centrale de Lille / CRIStAL-CNRS):** Prof. Guilherme Espindola-Winck

---

## Objetivo Geral

Preencher a lacuna didática entre a teoria formal de **Sistemas a Eventos Discretos (SEDs)** — em especial **Redes de Petri** e **Álgebra Tropical (Max-Plus)** — e o **embarque industrial real** em Controladores Lógicos Programáveis (CLPs **Schneider Electric**, nas linguagens **SFC/Grafcet** e **Texto Estruturado — ST** da norma IEC 61131-3), utilizando como planta de estudo e validação a maquete ferroviária didática ***Centrale Rail*** (laboratório CRIStAL, Lille).

---

## Cenário de Estudo (Problema das 3 Cidades)

O estudo de caso recorta uma malha regional sobre a plataforma *Centrale Rail* interligando três localidades:

- **Cidade A:** Estação de passageiros (`TI06`) e terminal de cargas (`TI07`).
- **Cidade B:** Pátio ferroviário de cargas (`TI09`) e estação central de passageiros (`TI10`, ponto de transbordo).
- **Cidade S:** Estação regional de passageiros (`T25`).

A operação envolve **3 linhas bidirecionais**:

1. **Linha de Carga (`TI07` $\leftrightarrow$ `TI09`):** Utiliza a via única central (`A9–A8–A7–A11`), o nó superior de `PA3` e o corredor paralelo interno (`T27–T28`).
2. **Linha Interurbana de Passageiros (`TI06` $\leftrightarrow$ `TI10`):** Compartilha a via única central (`A9–A8–A7–A11`), atravessa o par acoplado `PA3` e segue pelo corredor de passageiros da Cidade B (`T29–TJ3`) até `TI10`.
3. **Linha Regional de Passageiros (`TI10` $\leftrightarrow$ `T25`):** Opera entre `TI10` e `T25` via `T29–TJ3` e o nó inferior de `PA3`. Não há ligação direta operável entre a Cidade S e a Cidade A, exigindo transbordo em `TI10`.

Pontos críticos de compartilhamento mapeados entre as linhas:
- `P_VU` — Via única compartilhada (`A9–A8–A7–A11`)
- `P_PA3` — Par de bifurcações acopladas solidariamente (`PA3`)
- `P_COR_B` — Corredor de passageiros da Cidade B (`T29–TJ3`)
- `P_TI10` — Estação compartilhada de passageiros e transbordo (`TI10`)

---

## Estrutura do Repositório

```text
pfc-centrale-rail/
├── README.md                    # Visão geral do PFC, arquitetura e status das entregas
├── CONTEXT.md                   # Premissas técnicas, dicionário padrão e regra do Overleaf
├── .gitignore                   # Exclusões para LaTeX, Python e MATLAB/Scicoslab
├── docs/                        # Documentação estática de apoio e referências
│   ├── proposta/                # PDF compilado da proposta aprovada
│   └── referencias/             # Manuais da maquete Centrale Rail, CLP e materiais de referência
├── relatorios/                  # Espelho direto do projeto Overleaf (estrutura preservada)
│   ├── bibliografia.bib         # Base bibliográfica compartilhada
│   ├── proposta.tex             # Proposta do PFC
│   ├── relatorio_parcial_1.tex  # Relatório Parcial 1
│   ├── relatorio_parcial_2.tex  # Relatório Parcial 2
│   ├── relatorio_parcial_3.tex  # Relatório Parcial 3 (foco atual)
│   ├── figuras_proposta/        # Imagens da Proposta
│   ├── figuras_relatorio1/      # Imagens do Relatório 1
│   ├── figuras_relatorio2/      # Imagens do Relatório 2
│   ├── figuras_relatorio3/      # Imagens do Relatório 3
│   └── tikz/                    # Diagramas vetoriais TikZ (Redes de Petri e esquemas)
├── modelos/
│   └── petri/                   # Especificações e arquivos fonte das Redes de Petri
├── simulacoes/                  # Scripts de simulação e análise (Scicoslab / MATLAB / Python)
└── clp/                         # Código industrial em SFC/Grafcet e ST para CLP Schneider
```

> **Atenção (Espelhamento do Overleaf):** A hierarquia interna de `relatorios/` corresponde exatamente ao projeto no Overleaf. Arquivos `.tex`, `bibliografia.bib` e pastas `figuras_*` não devem ser movidos ou renomeados para preservar todos os caminhos relativos de `\includegraphics` e `\bibliography`.

---

## Status Atual das Entregas

### Relatórios

| Entrega | Arquivo | Referência | Status | Escopo Principal |
| :--- | :--- | :--- | :--- | :--- |
| **Proposta** | `relatorios/proposta.tex` | Agosto/2026 | Concluído | Escopo geral, parceria UFMG–Centrale Lille, objetivos e cronograma em 5 etapas. |
| **Relatório Parcial 1** | `relatorios/relatorio_parcial_1.tex` | Setembro/2026 | Concluído | Revisão bibliográfica (lacuna de embarque industrial para Álgebra Tropical) e recorte preliminar da *Centrale Rail*. |
| **Relatório Parcial 2** | `relatorios/relatorio_parcial_2.tex` | Novembro/2026 | Concluído | Mapeamento de I/O (`c0–69`, `Tx`, `TIx`, `Ax`, `PAx`, `TJx`), exemplo de concorrência (Trem Vermelho × Trem Roxo) e definição formal do problema das 3 cidades e 3 linhas. |
| **Relatório Parcial 3** | `relatorios/relatorio_parcial_3.tex` | Dezembro/2026 | Elaborado | Modelagem macro em nível supervisório com **3 Redes de Petri separadas** (`relatorios/tikz/`), dicionário único de variáveis padrão (9 lugares) e temporizações parametrizadas (sem equações tropicais nem tempos numéricos fixos). |

### Macroetapas do Cronograma (PFC I e II)

1. **Etapa 1 — Modelagem da Planta e Abstração Teórica:** Mapeamento da malha e modelagem via Redes de Petri e Modelos Tropicais Lineares *(em consolidação)*.
2. **Etapa 2 — Síntese da Lógica de Controle:** Regras de prioridade, intertravamento, alocação segura de recursos e validação contra colisões/*deadlocks* *(em andamento)*.
3. **Etapa 3 — Implementação no Ambiente Industrial (CLP):** Tradução para SFC/Grafcet e ST voltada ao CLP Schneider e simulação *offline* *(planejada)*.
4. **Etapa 4 — Emulação e Testes Práticos:** Embarque remoto e validação física na maquete *Centrale Rail* no CRIStAL *(planejada)*.
5. **Etapa 5 — Elaboração do Relatório Final:** Consolidação do material didático e defesa do PFC *(planejada)*.

---

## Ferramentas e Ambiente

- **Documentação e Diagramas:** LaTeX (Overleaf) e TikZ (`relatorios/tikz/`).
- **Modelagem e Simulação Algébrica:** Redes de Petri, Scicoslab / MATLAB / Python (`modelos/petri/` e `simulacoes/`).
- **Automação Industrial:** EcoStruxure Control Expert / Unity Pro para CLP Schneider Electric — linguagens SFC e ST (`clp/`).
