# Inteiro

| Expressão | Portugol Studio | VisualG | Portugol IDE |
|-----------|-----------------|---------|--------------|
| inteiro   | Válido          | Válido  | Válido       |

`inteiro` declara `n` variáveis inteiras, ou seja, sem parte decimal. As variáveis devem ser separadas por vírgula quando mais de uma variável é declarada na mesma linha.

## Exemplos de uso

    inteiro a
    inteiro b, c, d

# Real

| Expressão | Portugol Studio | VisualG | Portugol IDE |
|-----------|-----------------|---------|--------------|
| real      | Válido          | Válido  | Válido       |

`inteiro` declara `n` variáveis reais, ou seja, com parte decimal. As variáveis devem ser separadas por vírgula quando mais de uma variável é declarada na mesma linha.

## Exemplos de uso

    real r1
    real r2, r3, r4

# Texto / Cadeia

| Expressão | Portugol Studio | VisualG | Portugol IDE |
|-----------|-----------------|---------|--------------|
| texto     | Inválido        | Válido  | Válido       |
| cadeia    | Válido          |         | Inválido     |

`texto`, ou `cadeia` (no Portugol Studio), declara `n` variáveis que são sequências de caracteres, popularmente conhecidas como `string` em outras linguagens de programação. São, basicamente, vetores de caracteres com algumas capacidades adicionais.

## Exemplos de uso

### Portugol IDE

    texto t1
    texto t2, t3, t4

### Portugol Studio

    cadeia t1
    cadeia t2, t3, t4

# Lógico / Logico

| Expressão | Portugol Studio | VisualG | Portugol IDE |
|-----------|-----------------|---------|--------------|
| lógico    | Inválido        |         | Válido       |
| logico    | Válido          | Válido  | Válido       |

`lógico` declara `n` variáveis cujo valor pode ser `verdadeiro` ou `falso`, popularmente conhecido como `boolean` (Booleano) em outras linguagens de programação.

## Exemplos de Uso

### Todas as IDEs

    logico l1
    logico l1, l2, l3

### Portugol IDE

    lógico l1
    lógico l1, l2, l3