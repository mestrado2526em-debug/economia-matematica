---
title: "Aula 4: Limites, continuidade e derivada"
---

# Aula 4: Limites, continuidade e o conceito de derivada

*7 de dezembro de 2026*

Até aqui todas as relações eram retas. Nesta aula tratamos três situações em que isso deixa de chegar: o custo médio que se aproxima de um valor sem lá chegar (dessalinização), a fatura da água que dá um salto de escalão para escalão, e o custo de uma padaria que cresce cada vez mais depressa. Para isso precisamos de três ideias, por esta ordem: **limite**, **continuidade** e **derivada**.

## Materiais da aula

<div class="grid cards" markdown>

-   :material-file-document-outline: **Apontamento da aula**

    ---

    Texto completo, com exemplos resolvidos passo a passo e exercícios.

    [:material-eye: Abrir](Aula4_Limites_Continuidade_Derivada.pdf){ target="_blank" }
    · [:material-download: Descarregar](Aula4_Limites_Continuidade_Derivada.pdf){ download }

-   :material-pencil-box-outline: **Ficha de exercícios**

    ---

    14 questões em quatro partes: limites, limites no infinito, continuidade e derivada.

    [:material-eye: Abrir](ficha.pdf){ target="_blank" }
    · [:material-download: Descarregar](ficha.pdf){ download }

-   :material-presentation: **Apresentação da aula**

    ---

    55 diapositivos, versão sem pausas, para rever e imprimir.

    [:material-eye: Abrir](slides.pdf){ target="_blank" }
    · [:material-download: Descarregar](slides.pdf){ download }

</div>

## Objetivos

No fim da aula, deves ser capaz de:

- calcular limites, incluindo limites laterais, indeterminações $0/0$ e limites no infinito;
- decidir se uma função é contínua num ponto e usar o teorema de Bolzano-Cauchy para garantir que um equilíbrio existe;
- calcular uma derivada pela definição e interpretá-la como declive da tangente e como taxa de variação instantânea;
- interpretar o custo marginal e reconhecer funções contínuas sem derivada (tarifas por escalões).

## Plano da aula

| Hora | Conteúdo |
|---|---|
| 1.ª | A ideia de limite; limites laterais e limite segundo Heine; cálculo de limites e indeterminações |
| 2.ª | Limites no infinito (custo médio, juros compostos e o número $e$); continuidade e o teorema de Bolzano-Cauchy |
| 3.ª | A derivada como limite; derivada e continuidade; o custo marginal |

## O que é preciso saber

Funções e gráficos (Aula 1), modelos de mercado (Aula 2) e fatorização de polinómios.

## Com software

Em Python (biblioteca *sympy*), `limit((x**2-1)/(x-1), x, 1)` dá 2 e `diff(2000+500*q+5*q**2, q)` dá `10*q + 500`. No GeoGebra, `Limite(f, 1)` e `Tangente(10, C)`.

## Seguinte

[Aula 5: Regras de derivação, diferencial, análise marginal e elasticidade](../aula-05/index.md)
