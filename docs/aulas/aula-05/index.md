---
title: "Aula 5: Regras de derivação e elasticidade"
---

# Aula 5: Regras de derivação, diferencial, análise marginal e elasticidade

*8 de dezembro de 2026*

Na Aula 4 calculámos derivadas pela definição, um limite de cada vez. Nesta aula construímos as **regras de derivação**, que tornam o cálculo quase mecânico, e usamo-las para responder a perguntas económicas: quanto custa a unidade seguinte, quanto rende mais um trabalhador, e se baixar o preço aumenta ou diminui a receita.

[:material-download: Descarregar o apontamento (PDF)](Aula5_Regras_Derivacao_Marginal_Elasticidade.pdf){ .md-button .md-button--primary }

## Objetivos

No fim da aula, deves ser capaz de:

- derivar funções com as regras da soma, do produto, do quociente e da função composta, incluindo exponenciais e logaritmos;
- calcular e interpretar derivadas de segunda ordem (rendimentos decrescentes, custo marginal crescente);
- usar o diferencial para aproximar variações;
- calcular e interpretar custo, receita e lucro marginais, e relacionar o marginal com o médio;
- calcular elasticidades (arco e pontual), relacioná-las com a receita e usar a derivada logarítmica para obter taxas de crescimento.

## Plano da aula

| Hora | Conteúdo |
|---|---|
| 1.ª | Regras básicas, produto, quociente e função composta |
| 2.ª | Exponencial e logaritmo; taxas de crescimento; derivadas de ordem superior; diferencial |
| 3.ª | Análise marginal e elasticidade |

## Em resumo

- Regras: $(x^\alpha)' = \alpha x^{\alpha-1}$; $(fg)' = f'g + fg'$; $(f/g)' = (f'g - fg')/g^2$; $\big(f(g(x))\big)' = f'(g(x))\,g'(x)$.
- $(e^u)' = u'e^u$ e $(\ln u)' = u'/u$. A taxa de crescimento de $y$ é $g_y = y'/y = (\ln y)'$.
- O custo médio desce enquanto o custo marginal está abaixo dele.
- Elasticidade: $\varepsilon = Q'(P)\,P/Q$, e $R'(P) = Q\,(1+\varepsilon)$.

## O que é preciso saber

A definição de derivada e a reta tangente ([Aula 4](../aula-04/index.md)); as funções exponencial e logarítmica (Aula 1); o mercado do atum (Aula 2).

## Com software

Em Python, `diff((3*x**2+1)**4, x)` aplica a regra da cadeia e `simplify(diff(Q,P)*P/Q)` dá a elasticidade. No GeoGebra, `Derivada(f)` desenha $f'$ e `Derivada(f, 2)` desenha $f''$.

## Anterior

[Aula 4: Limites, continuidade e o conceito de derivada](../aula-04/index.md)
