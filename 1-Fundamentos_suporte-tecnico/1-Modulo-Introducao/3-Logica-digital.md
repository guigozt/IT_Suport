# 🔢 Lógica Digital e Sistema Binário

## 💡 O que um Computador Calcula?

Computadores realizam **milhões ou bilhões de cálculos simples por segundo**, comparando apenas **uns (`1`) e zeros (`0`)**. Mesmo tarefas complexas (como rodar um jogo ou editar um vídeo) são feitas a partir de operações básicas de adição e comparação em binário.

- **Sistema Binário:** Usa apenas dois dígitos (`0` e `1`) para representar dados e instruções. Assim como usamos letras para formar palavras, o computador usa **bits** para formar informações.
- **Bit:** É a menor unidade de informação (um dígito binário: `0` ou `1`).
- **Byte:** Conjunto de **8 bits** (`8 bits = 1 byte`). Um byte pode representar **256 valores possíveis** (de `0` a `255`), o suficiente para armazenar letras, números e símbolos.

> [!IMPORTANT]
> Tudo o que vemos no computador — textos, imagens, áudios e vídeos — é representado em **binário**. Entender essa base é fundamental para avançar nos estudos de TI.

---

## 🔌 Como o Binário Funciona na Prática?

O sistema binário representa **dois estados**, como uma lâmpada **ligada (`1`)** ou **desligada (`0`)**.

- **Origem Histórica:** A ideia vem dos **cartões perfurados** do tear de Jacquard, onde a presença ou ausência de furos indicava estados ligados ou desligados.
- **Transistores:** Hoje, os computadores usam **transistores** microscópicos que permitem (`1`) ou bloqueiam (`0`) a passagem de corrente elétrica.
- **Portas Lógicas:** Combinam esses sinais elétricos para realizar operações lógicas e tomar decisões, servindo de base para que compiladores traduzam instruções humanas em código de máquina.

---

## 🧮 Sistema Binário (Base 2) vs. Decimal (Base 10)

Humanos contam usando o sistema **decimal** (10 dígitos: `0` a `9`). Computadores usam o **binário** (2 dígitos: `0` e `1`).

Em um número binário de 1 byte (8 bits), cada posição vale uma **potência de 2**, dobrando da direita para a esquerda:

| Posição (Potência de 2) | $2^7$ | $2^6$ | $2^5$ | $2^4$ | $2^3$ | $2^2$ | $2^1$ | $2^0$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Valor Decimal** | **128** | **64** | **32** | **16** | **8** | **4** | **2** | **1** |
| Exemplo: `00001010` | `0` | `0` | `0` | `0` | `1` | `0` | `1` | `0` |

> [!TIP]
> **Como converter Binário para Decimal?**
>
> Basta somar os valores das posições onde há o dígito `1`:
> - `00001010` = `8 + 2` = **`10`** em decimal.
> - **Aplicação com ASCII:** A letra `"h"` minúscula em binário é `01101000` (`64 + 32 + 8` = **`104`** em decimal).

---

## 🔤 Codificação de Caracteres e Cores

A **codificação de caracteres** funciona como um dicionário que traduz zeros e uns em letras, números e símbolos para que humanos possam ler.

| Padrão | Características |
| :--- | :--- |
| **ASCII** | Primeiro padrão amplamente usado. Representa o alfabeto inglês, dígitos e pontuação com **127 valores**, mas é limitado para outros idiomas e símbolos. |
| **Unicode** | Padrão universal que fornece uma forma consistente de representar caracteres de praticamente todos os idiomas e símbolos do mundo. |
| **UTF-8** | Padrão mais usado atualmente na web. Mantém compatibilidade com o ASCII e usa **múltiplos bytes** para representar caracteres complexos, como acentos e **emojis** 🚀. |

### 🎨 Representação de Cores (Modelo RGB)
Para exibir imagens na tela, o computador usa o modelo **RGB** (*Red, Green, Blue* — Vermelho, Verde e Azul). Cada pixel da tela combina diferentes intensidades dessas três cores, e cada intensidade é armazenada como um **valor binário**.
