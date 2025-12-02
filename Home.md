# 🏳️‍🌈 LLM-DEIA Classifier --- Wiki do Projeto (INF2102 -- PUC-Rio)

------------------------------------------------------------------------

# 📄 Breve Descrição

Este projeto utiliza LLMs para classificar postagens de redes sociais que
abordam **Diversidade, Equidade, Inclusão e Acessibilidade (DEIA)**.

Ele realiza duas classificações:

## 1. Subtema DEIA

-   Raça\
-   Gênero\
-   Inclusão\
-   LGBTQIA+

## 2. Posicionamento dos posts

-   Pro-DEIA\
-   Anti-DEIA\
-   Neutro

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

------------------------------------------------------------------------

# 🔭 Visão de Projeto

## ✅ Cenário Positivo 1

Ana analisa discursos sobre políticas de cotas. Ela insere:\
*"Ações afirmativas são essenciais para corrigir desigualdades
históricas."*\
O modelo retorna:\
- Subtema: raça\
- Posição: Pro-DEIA

## ✅ Cenário Positivo 2

Pedro pesquisa mensagens anti-LGBTQIA+. Ele insere:\
*"Casamento gay deveria ser proibido."*\
O modelo retorna:\
- Subtema: LGBTQIA+\
- Posição: Anti-DEIA

------------------------------------------------------------------------

## ❌ Cenário Negativo 1

Ironia:\
*"Claro que empresas contratam PCDs por inclusão... só que não."*\
O modelo classifica incorretamente como "pro".

## ❌ Cenário Negativo 2

Texto com múltiplos subtemas:\
*"Mulheres negras sofrem dupla exclusão."*\
O modelo retorna apenas "gênero", ignorando "raça".

------------------------------------------------------------------------

# 🧠 Documentação Técnica

## Requisitos Funcionais

-   Classificar subtema\
-   Classificar posição\
-   Executar os LLMs utilizando o HuggingFace\
-   Usar prompting Few-shot, One-shot e Zero-shot\
-   Retornar resposta estruturada

## Requisitos Não-Funcionais

-   Rodar em GPU (Colab)\
-   Notebook simples e reprodutível\
-   Baixa complexidade operacional
-   Python 3.10

------------------------------------------------------------------------

# 🏗 Arquitetura

    Entrada → Prompt → LLM → Subtema + Posicionamento do Post → Saída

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

    Texto: "Ideologia de gênero é um absurdo."
    Subtema: gênero
    Posição: anti

    Texto: {seu_texto}
    Subtema:
    Posição:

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

