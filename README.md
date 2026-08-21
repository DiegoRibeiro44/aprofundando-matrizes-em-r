# Aprofundando Matrizes em R

Experimento didático em **R** voltado à construção e manipulação de matrizes.

## Problema resolvido

Demonstrar operações matriciais, determinantes, transposição, inversa e padronização.

## Abordagem

- criação de matrizes manualmente;
- operações aritméticas e produtos matriciais;
- funções nativas para álgebra linear.

## Stack

- R (>= 4.0)
- R Markdown, rmdformats

O `packages.R` instala automaticamente o que faltar.

## Estrutura

```text
aprofundando-matrizes-em-r/
├── README.md
├── packages.R
├── outputs/
└── src/
    ├── aprofundando_matrizes_em_r.Rmd
    ├── logo.png
    └── style.css
```

## Como executar

A partir da **raiz do projeto**:

```r
source("packages.R")
rmarkdown::render("src/aprofundando_matrizes_em_r.Rmd")
```

## Resultado esperado

- relatório HTML com os exercícios de matrizes em R.
