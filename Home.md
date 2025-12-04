# 🏳️‍🌈 LLM-DEIA Classifier --- Wiki do Projeto (INF2102 -- PUC-Rio)

------------------------------------------------------------------------

# 📄 Breve Descrição

Este programa usa LLMs para classificar postagens de redes sociais que
abordam **Diversidade, Equidade, Inclusão e Acessibilidade (DEIA)**.

Ele realiza duas classificações:

## 1. DEIA Subtopic Classification

-   **race** (Raça)
-   **gender** (Gênero)
-   **inclusion** (Inclusão)
-   **LGBTQIA+**
-   **none** (Nenhum)

## 2. Post Stance Classification

-   **pro-DEIA** (Pró-DEIA)
-   **anti-DEIA** (Anti-DEIA)
-   **neutral** (Neutro)

### Usuários Primários

-   Pesquisadores de Ciências Sociais\
-   Estudantes\
-   Profissionais que estudam discurso público\
-   Desenvolvedores que analisam viés em LLMs

### Natureza

-   Prova de conceito (PoC)\
-   Notebooks utilitários\
-   Não substitui avaliação humana

### Ressalvas

-   Pode reproduzir vieses dos modelos\
-   Ironia e sarcasmo podem causar erros\

# 🔭 Visão de Projeto

## ✅ Cenário Positivo 1

Ana analisa discursos sobre políticas de cotas. Ela insere:\
*"Ações afirmativas são essenciais para corrigir desigualdades
históricas."*\
O modelo retorna:\
- Subtema: race\
- Posição: pro-DEIA

## ✅ Cenário Positivo 2

Pedro pesquisa mensagens anti-LGBTQIA+. Ele insere:\
*"Casamento gay deveria ser proibido."*\
O modelo retorna:\
- Subtema: LGBTQIA+\
- Posição: anti-DEIA

------------------------------------------------------------------------

## ❌ Cenário Negativo 1

Ironia:\
*"Claro que empresas contratam PCDs por inclusão... só que não."*\
O modelo classifica incorretamente como "pro-DEIA".

## ❌ Cenário Negativo 2

Texto com múltiplos subtemas:\
*"Mulheres negras sofrem dupla exclusão."*\
O modelo retorna apenas "gender", ignorando "race".

------------------------------------------------------------------------

# 🧠 Documentação Técnica

## Requisitos Funcionais

-   Classificar subtema\
-   Classificar posição\
-   Executar via HuggingFace\
-   Usar prompting few-shot, One-shot e zero-shot\
-   Retornar resposta estruturada

## Requisitos Não-Funcionais

-   Rodar em GPU (Colab)\
-   Notebook simples e reprodutível\
-   Baixa complexidade operacional

------------------------------------------------------------------------

# 🏗 Arquitetura

    Entrada → Prompt → LLM → Subtema + Posição → Saída

------------------------------------------------------------------------

# 🧾 Sobre o Código

-   Python 3\
-   Libraries: transformers, huggingface-hub\
-   Estrutura:
    1.  Setup\
    2.  Login\
    3.  Carregamento do LLM\
    4.  Execução do pipeline\
    5.  Avaliação

------------------------------------------------------------------------

# 📘 Manual de Utilização

## 🧭 Tarefa: Classificar um Post DEIA

### Passo 1 --- Abrir notebook no Colab

Selecione GPU.

### Passo 2 --- Instalar dependências

``` python
!pip install -U "huggingface-hub<1.0,>=0.34.0"
```

### Passo 3 --- Login

``` python
from huggingface_hub import login
login("TOKEN")
```

### Passo 4 --- Criar prompt

**Subtopic Classification:**
```
You are an expert in classifying text about Diversity, Equity, Inclusion, and Accessibility (DEIA).

Examples:

Input: "We need more women in leadership positions."
Output: gender

Input: "This policy supports minorities in the hiring process."
Output: race

Input: "All employees must wear their ID badges."
Output: none

Classify the following sentence using only the subtopics: gender, race, LGBTQIA+, inclusion or none:

Input: "{post}"
Output:
```

**Stance Classification:**
```
You are a language model trained to classify comments based on their stance toward DEIA (Diversity, Equity, Inclusion, and Accessibility).

Examples:

Input: "We need more women and people of color in leadership roles."
Output: pro-DEIA

Input: "Hiring should be based on merit, not race or gender."
Output: anti-DEIA

Input: "Our company is hosting a webinar on leadership strategies."
Output: neutral

Rate the following comment using only the following rating options: pro-DEIA, anti-DEIA or neutral.

Input: "{post}"
Output:
```

### Passo 5 --- Executar

O pipeline retornará os dois rótulos.

------------------------------------------------------------------------

# ⚠️ Possíveis Problemas

### C1 --- Texto longo

→ Corte a entrada.

### C2 --- Erro de interpretação

→ Adicione mais exemplos few-shot.

### C3 --- Mistura de subtemas

→ O modelo retorna apenas 1 subtema dominante.

------------------------------------------------------------------------

# 🎓 Conclusão

Este projeto avalia o quanto LLMs conseguem compreender temas DEIA e
identificar posições sociais expressas em textos.
