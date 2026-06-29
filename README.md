# Módulo 5 — Python: Programação Funcional

Exercícios práticos do curso EBAC sobre **funções lambda**, **map**, **filter** e **reduce**, aplicados a um dataset de empréstimos de crédito.

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| `module_5_exercise_revisado.ipynb` | Caderno com os exercícios e soluções |
| `credito.csv` | Base com 10 registros de empréstimos por vendedor |

## Contexto dos dados

O arquivo `credito.csv` contém empréstimos com as colunas:

- `id_vendedor` — identificador do vendedor
- `valor_emprestimos` — valor total dos empréstimos
- `quantidade_emprestimos` — número de empréstimos
- `data` — data do registro (formato `YYYYMMDD`)

Os dados são lidos manualmente (sem pandas) em uma lista de dicionários chamada `emprestimos`. Cada chave do dicionário é uma `str`, o que exige conversão de tipos antes de qualquer cálculo numérico.

## Soluções implementadas

### 1. `map` — extração e conversão de valores

```python
valor_emprestimos_lista = list(map(
    lambda emprestimo: float(emprestimo['valor_emprestimos']),
    emprestimos
))
```

**O que faz:** percorre cada dicionário, extrai a chave `valor_emprestimos` e converte de `str` para `float`.

### 2. `filter` — remoção de valores inválidos

```python
valor_emprestimos_lista_filtrada = list(filter(
    lambda valor: valor > 0,
    valor_emprestimos_lista
))
```

**O que faz:** descarta valores negativos (`-8008.0` e `-4151.0`), que representam erros na base. Restam **8 registros válidos**.

### 3. `reduce` — métricas estatísticas

| Métrica | Resultado |
|---|---|
| Soma | `14872.55` |
| Média aritmética | `1859.07` |
| Desvio padrão amostral | `1271.99` |

## Notas e aprendizados

### Funções lambda

A **lambda** é uma função anônima de uma única expressão. Ela serve bem como argumento de `map`, `filter` e `reduce`, quando a lógica é curta e não precisa de um nome próprio.

```python
lambda valor: valor > 0          # retorna True ou False
lambda x, y: x + y               # acumula a soma
lambda emprestimo: float(...)    # transforma cada item
```

**Quando usar:** operações simples e descartáveis. Para lógica mais complexa ou reutilizável, prefira uma função `def` com nome.

### `map` — transformar cada elemento

`map(funcao, iteravel)` aplica a função a **todos** os elementos e devolve um iterador. É o equivalente funcional de um `for` que constrói uma nova lista transformada.

- Entrada: lista de dicionários
- Saída: lista de floats

### `filter` — selecionar elementos

`filter(funcao, iteravel)` mantém apenas os elementos para os quais a função retorna `True`. A função de filtro deve retornar um booleano.

Neste exercício, o filtro simula uma etapa de **limpeza de dados** — etapa comum em pipelines de análise antes de calcular estatísticas.

### `reduce` — agregar valores

`reduce(funcao, iteravel[, valor_inicial])` combina todos os elementos em um único resultado, acumulando de forma sequencial:

```
reduce(f, [a, b, c, d])  →  f(f(f(a, b), c), d)
```

Importada de `functools`:

```python
from functools import reduce
```

**Soma:** acumula com `lambda x, y: x + y`.

**Média:** soma com `reduce` e divide pelo tamanho da lista com `len()`.

**Desvio padrão amostral:** usa `reduce` para somar os quadrados das diferenças em relação à média, depois aplica:

```
s = sqrt( Σ(xi - x̄)² / (n - 1) )
```

O valor inicial `0` no `reduce` do desafio evita erro quando a lista está vazia e deixa explícito o ponto de partida do acumulador.

### Programação funcional vs. imperativa

| Abordagem | Exemplo |
|---|---|
| Imperativa | `for` + `append` |
| Funcional | `map` / `filter` / `reduce` |

A abordagem funcional enfatiza **transformações encadeadas** sobre os dados, sem mutar listas no meio do caminho. Em Python moderno, **list comprehensions** (`[float(e['valor_emprestimos']) for e in emprestimos]`) são equivalentes e muito usadas, mas este módulo foca nas primitivas funcionais por serem base de conceitos presentes em outras linguagens e bibliotecas (JavaScript, Spark, etc.).

### Detalhes práticos

- **`map` e `filter` retornam iteradores** em Python 3 — use `list()` para materializar o resultado quando precisar inspecionar ou reutilizar.
- **Tipos importam:** valores lidos do CSV são strings; esquecer o `float()` gera erros ou resultados incorretos em comparações e cálculos.
- **Precisão de ponto flutuante:** resultados como `14872.550000000001` são normais em Python; para exibição financeira, considere arredondamento ou o módulo `decimal`.

## Como executar

1. Abra `module_5_exercise_revisado.ipynb` no Jupyter ou VS Code.
2. Execute as células na ordem, da preparação do ambiente até o desafio.
3. Confira os outputs esperados nos comentários de cada célula de verificação.

Alternativamente, com Python instalado:

```bash
jupyter notebook module_5_exercise_revisado.ipynb
```

## Referências

- [Média aritmética — Wikipédia](https://pt.wikipedia.org/wiki/M%C3%A9dia#M%C3%A9dia_aritm%C3%A9tica)
- [Desvio padrão — Wikipédia](https://pt.wikipedia.org/wiki/Desvio_padr%C3%A3o)
- [Documentação: functools.reduce](https://docs.python.org/3/library/functools.html#functools.reduce)
