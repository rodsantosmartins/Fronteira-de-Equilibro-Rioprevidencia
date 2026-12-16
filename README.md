# Fronteira de Equilíbrio Previdenciário

Calculadora do Brent de equilíbrio do Rioprevidência em 2027.

A página mostra, para o Brent médio, o câmbio médio e a produção escolhidos, se a receita de royalties e participação especial (R&PE) destinada ao Rioprevidência cobre a necessidade de aporte da previdência do Estado do Rio de Janeiro. O conjunto de combinações de Brent e câmbio em que as duas se igualam é a Fronteira de Equilíbrio Previdenciário.

## Como usar

Acessar https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/ ou abrir `index.html` no navegador. Não há instalação nem servidor.

- **Calculadora.** Escolher o Brent, o câmbio e a variação da produção. A página devolve o excedente ou a insuficiência financeira, o Brent, o câmbio e a produção de equilíbrio, e a conta do cenário, com as destinações obrigatórias da receita bruta (PASEP, municípios, FECAM, FISED, FSERJ e FUNPDEC). Clicar ou arrastar no mapa também escolhe o cenário. Os botões de cenários de referência (Pessimista, PLOA, Revisão e Otimista) preenchem os três valores de uma vez.
- **Calculadora mensal.** Brent, câmbio e produção por mês de produção e receita, benefícios, contribuições e encargos por mês de caixa, cada um com valor previsto e valor realizado. O previsto segue o cenário escolhido na guia Calculadora e pode ser alterado mês a mês; o realizado, quando preenchido, substitui o previsto. A guia mostra o resultado de cada mês, o acumulado no ano, o Brent de equilíbrio nos meses ainda sem valor realizado e, no fim, a conta do ano, da receita bruta ao resultado, com as destinações obrigatórias.
- **Tabela de cenários.** Resultado, receita do Rioprevidência ou receita bruta do Estado por Brent e câmbio, em R$ milhões.
- **Premissas.** Alterar os componentes da necessidade de aporte. As alterações ficam guardadas apenas no navegador.
- **Metodologia.** Texto em formato de artigo com o método da calculadora, cujos números e tabelas acompanham o cenário, a produção e as premissas escolhidos, com relatório em PDF (A4). O PDF é gerado no navegador pela biblioteca pdfmake (licença MIT), carregada da internet no primeiro uso. O texto cobre: necessidade de aporte, resposta da receita, destinações obrigatórias, pontos de equilíbrio, sensibilidades, cenários e calculadora mensal.

## Método

Brent (B) e câmbio (c) são médias de novembro de 2026 a outubro de 2027, os meses de produção que geram a receita de 2027. Os royalties entram no caixa dois meses após a produção; a participação especial é trimestral, paga em fevereiro, maio, agosto e novembro, e a de fevereiro refere-se a outubro, novembro e dezembro do ano anterior. O fator de produção (q) vale 1 na previsão.

```
Necessidade de aporte        N(c) = N0 + E · c / cE
Receita líquida              L(B, c, q) = K0 + q · (K1 + β · B · c / c0)
FSERJ                        F = 30% · max(0, L − base de 2026)
Receita do Rioprevidência    R = L − F
Resultado                    S = R − N
Brent de equilíbrio          B*(c, q) = c0 · (N0 − K0 − q · K1) / (q · β · c) + (c0 / cE) · E / (q · β)
Câmbio de equilíbrio         c*(B, q) = (N0 − K0 − q · K1) / (q · β · B / c0 − E / cE)
Produção de equilíbrio       q*(B, c) = (N(c) − K0) / (K1 + β · B · c / c0)
```

A receita é afim no preço do barril em reais e proporcional à produção. Os coeficientes vêm do recálculo do modelo de previsão de R&PE do Estado, com os royalties a dois meses da produção: em cenários com Brent de US$ 50 a US$ 125, câmbio de R$ 4,40 a R$ 6,80 e produção até 30% abaixo ou acima da prevista, a fórmula reproduziu o modelo sem resíduo. A previsão usada na calibração, que é o cenário Revisão, tem Brent médio de US$ 88,39 e câmbio médio de R$ 5,54. Os câmbios aparecem com duas casas decimais; o da Revisão é a média mensal da previsão e entra no cálculo sem arredondamento.

| Parâmetro | Valor |
| --- | --- |
| N0, benefícios menos contribuições | R$ 22.770,7 milhões |
| E, encargos de antecipação de royalties ao câmbio de R$ 5,20 | R$ 757,5 milhões |
| K0 | −R$ 4.526,7 milhões |
| K1 | R$ 3.087,0 milhões |
| β, por US$ de Brent ao câmbio de R$ 5,54 | R$ 345,0 milhões |
| c0, câmbio da calibração | R$ 5,54 |
| Base de 2026 do FSERJ, receita líquida do Rioprevidência | R$ 26.400,9 milhões |
| cE, câmbio de referência dos encargos | R$ 5,20 |

Com esses valores, o Brent de equilíbrio de 2027 é 388,55 dividido pelo câmbio, mais 2,34, em US$ por barril. A parcela de US$ 2,34 vem dos encargos de antecipação, que são indexados ao dólar. As três fórmulas de equilíbrio acima valem sem aporte ao FSERJ, que é o caso na fronteira com as premissas padrão: ali a receita líquida do Rioprevidência fica abaixo da base de 2026. Quando há aporte, a calculadora resolve o equilíbrio com a receita já reduzida. Os encargos são o valor da legislação orçamentária, tomado ao câmbio de R$ 5,20 do cenário PLOA (hipótese).

## Cenário Revisão

Cenário em que a página abre: as premissas da última revisão da previsão de receita de R&PE, com Brent de US$ 88,39, câmbio de R$ 5,54 e a produção da previsão.

| Medida | Valor |
| --- | --- |
| Receita bruta de R&PE do Estado | R$ 34,76 bilhões |
| FSERJ | R$ 0,80 bilhão |
| R&PE destinada ao Rioprevidência | R$ 28,26 bilhões |
| Necessidade de aporte | R$ 23,58 bilhões |
| Excedente financeiro | R$ 4,68 bilhões |
| Brent de equilíbrio | US$ 72,52 |
| Câmbio de equilíbrio | R$ 4,52 |
| Produção de equilíbrio | 16,3% abaixo da prevista |

Nesse cenário há aporte ao FSERJ, que fica com 30% de cada ganho da receita líquida: cada US$ 1 no Brent altera o resultado em R$ 241 milhões; cada R$ 0,10 no câmbio, em R$ 371 milhões; cada 1% na produção, em R$ 235 milhões. A folga equivale a uma queda de 18,0% no Brent.

As destinações obrigatórias somam R$ 6,50 bilhões: PASEP, R$ 0,35 bilhão; municípios, R$ 2,45 bilhões; FECAM, R$ 1,60 bilhão; FISED, R$ 1,29 bilhão; FSERJ, R$ 0,80 bilhão; FUNPDEC, R$ 0,02 bilhão. O FSERJ recebe 30% do ganho, em relação a 2026, da receita líquida do Rioprevidência antes da securitização, isto é, a receita bruta menos PASEP, municípios, FECAM, FISED e FUNPDEC; a base de 2026 é a da 10ª revisão da receita daquele ano. Sem ganho, não há aporte. O FUNPDEC tem linha própria, e o valor do FECAM já está sem ele.

## Cenário PLOA

Brent de US$ 81,58 e câmbio de R$ 5,20, com a produção da previsão. Neste cenário, a receita bruta e a do Rioprevidência são os valores oficiais extraídos da legislação orçamentária de 2027, no ano e por mês de caixa, e os pontos de equilíbrio partem deles, com as respostas do modelo. Nos demais cenários, a receita é calculada pelo modelo.

| Medida | Valor |
| --- | --- |
| Receita bruta de R&PE do Estado | R$ 29,55 bilhões |
| R&PE destinada ao Rioprevidência | R$ 24,60 bilhões |
| Necessidade de aporte | R$ 23,53 bilhões |
| Excedente financeiro | R$ 1,07 bilhão |
| Brent de equilíbrio | US$ 78,29 |
| Câmbio de equilíbrio | R$ 4,98 |
| Produção de equilíbrio | 3,6% abaixo da prevista |

As destinações obrigatórias oficiais somam R$ 4,96 bilhões: PASEP, R$ 0,30 bilhão; municípios, R$ 2,21 bilhões; FECAM, R$ 1,35 bilhão; FISED, R$ 1,08 bilhão; FSERJ, sem recursos; FUNPDEC, R$ 0,02 bilhão.

Em torno desse cenário, pelo modelo, cada US$ 1 no Brent altera o resultado em R$ 324 milhões; cada R$ 0,10 no câmbio, em R$ 494 milhões; cada 1% na produção, em R$ 295 milhões.

## Cenários de referência

| Cenário | Brent | Câmbio | Barril em reais | Resultado | Cobertura |
| --- | --- | --- | --- | --- | --- |
| Pessimista | US$ 70,00 | R$ 4,85 | R$ 339,50 | −R$ 3,76 bilhões | 84,0% |
| PLOA | US$ 81,58 | R$ 5,20 | R$ 424,22 | R$ 1,07 bilhão | 104,5% |
| Revisão | US$ 88,39 | R$ 5,54 | R$ 489,37 | R$ 4,68 bilhões | 119,8% |
| Otimista | US$ 100,00 | R$ 5,85 | R$ 585,00 | R$ 8,81 bilhões | 137,3% |

O PLOA traz as premissas do projeto de lei orçamentária, com o barril em reais 13% abaixo do cenário Revisão. O pessimista fica cerca de 31% abaixo e o otimista, cerca de 20% acima. Em todos, a produção segue a previsão do modelo. No pessimista, a receita não cobre a necessidade de aporte.

## Calculadora mensal

A receita do Rioprevidência em cada mês de caixa k soma uma parte fixa e a resposta a cada mês de produção i:

```
Receita do mês de caixa      R_k = A_k + Σ_i q_i · (H_ik + G_ik · B_i · c_i)
Necessidade do mês           N_k = benefícios_k − contribuições_k + encargos_k
Resultado do ano             S = Σ_k (R_k − N_k)
```

Os coeficientes A, H e G vêm do mesmo recálculo do modelo de previsão, com um mês de produção alterado de cada vez; em trajetórias com Brent, câmbio e produção diferentes em cada mês, a soma reproduziu o modelo mês a mês sem resíduo. A produção de novembro de 2026 entra no caixa de janeiro (royalties) e de fevereiro (participação especial); a de outubro de 2027, no de dezembro, e sua participação especial fica para fevereiro de 2028.

O previsto de cada mês segue o cenário escolhido na guia Calculadora, que abre na Revisão; a guia mensal não tem seleção de cenário própria. No perfil da Revisão, cada mês mantém a proporção da trajetória dessa previsão e o resultado do ano coincide com o da calculadora. No valor constante, todos os meses recebem o Brent e o câmbio médios do cenário: na Revisão, o excedente passa de R$ 4,68 bilhões para R$ 4,54 bilhões. O FSERJ do ano é descontado da receita prevista de dezembro. No cenário PLOA, o previsto usa a trajetória mensal de Brent e câmbio e a receita mensal oficiais; valores alterados ou realizados deslocam essa receita pelas respostas do modelo.

Na despesa, os benefícios entram em 13 parcelas, com a 13ª em dezembro, e os encargos de antecipação em 12 parcelas iguais; as duas distribuições são hipóteses. As contribuições seguem a estimativa mensal de receita para 2027. Todos os valores mensais podem ser alterados, e os valores digitados ficam guardados apenas no navegador.

A conta do ano, no fim da guia, soma os meses: a receita bruta e cada destinação obrigatória respondem a cada mês de produção pela mesma forma da receita do Rioprevidência, com coeficientes medidos no mesmo recálculo, que reproduziram o modelo sem resíduo. Quando há receita realizada, uma linha mostra a diferença entre o realizado e o previsto nos meses preenchidos.

A última seção compara o projetado na guia, com o previsto e o realizado, com os valores oficiais da LOA 2027: Brent, câmbio e produção médios, receita bruta, destinações obrigatórias, receita do Rioprevidência, necessidade de aporte e resultado no ano. Na LOA, a necessidade de aporte é a das premissas padrão ao câmbio de R$ 5,20.

## Limites

- Alíquotas efetivas e deduções de participação especial ficam fixas. Para preços ou volumes muito distantes da previsão usada na calibração, a receita real se comportaria de forma menos regular.
- A variação de produção é aplicada por igual a petróleo e gás, em todos os campos e meses. O efeito sobre a participação especial tende a ser maior do que o mostrado.
- A guia Calculadora mantém o perfil mensal de preços da previsão usada na calibração. Um cenário com outra distribuição ao longo dos meses dá receita diferente para a mesma média; a guia Calculadora mensal permite alterar cada mês.
- A distribuição mensal de benefícios e encargos é hipótese, não cronograma de caixa.
- Na receita realizada, o preço de referência da ANP não acompanha exatamente o Brent; por isso a guia mensal aceita o valor creditado em cada mês.
- A fronteira indica onde está o equilíbrio, não a probabilidade de cruzá-lo.

## Fontes

Previsão de R&PE do Estado do Rio de Janeiro para 2027 e receitas e despesas previdenciárias de 14 de dezembro de 2026 (totais do ano e estimativa mensal das contribuições). Previsão de R&PE de 2026, 10ª revisão, para a base do FSERJ. Valores oficiais do cenário PLOA extraídos da legislação orçamentária de 2027.

## Autoria

Rodrigo Martins e Sarah Toledo, pesquisadores criadores da calculadora.

## Como citar

MARTINS, Rodrigo; TOLEDO, Sarah. **Fronteira de Equilíbrio Previdenciário**: calculadora do Brent de equilíbrio do Rioprevidência. Versão 1.0.0. Rio de Janeiro, 2026. Disponível em: https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/.

Os dados de citação em formato legível por máquina estão em `CITATION.cff`.

## Licença

O código e o texto desta página estão sob a licença MIT (arquivo `LICENSE`): podem ser usados, alterados e redistribuídos, desde que se mantenha o aviso com o nome dos autores. A licença não abrange os dados de previsão do Estado do Rio de Janeiro usados na calibração.
