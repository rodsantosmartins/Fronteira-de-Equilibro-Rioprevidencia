# Fronteira de Equilíbrio Previdenciário

Calculadora do Brent de equilíbrio do Rioprevidência em 2027.

A página mostra, para o Brent médio, o câmbio médio e a produção escolhidos, se a receita de royalties e participação especial (R&PE) destinada ao Rioprevidência cobre a necessidade de aporte da previdência do Estado do Rio de Janeiro. O conjunto de combinações de Brent e câmbio em que as duas se igualam é a Fronteira de Equilíbrio Previdenciário.

## Como usar

Abrir `index.html` no navegador ou acessar o endereço em que a página estiver publicada. Não há instalação nem servidor.

- **Calculadora.** Escolher o Brent, o câmbio e a variação da produção. A página devolve o excedente ou a insuficiência financeira, o Brent, o câmbio e a produção de equilíbrio, e a conta do cenário. Clicar ou arrastar no mapa também escolhe o cenário.
- **Tabela de cenários.** Resultado, receita do Rioprevidência ou receita bruta do Estado por Brent e câmbio, em R$ milhões.
- **Premissas.** Alterar os componentes da necessidade de aporte. As alterações ficam guardadas apenas no navegador.

## Método

Brent (B) e câmbio (c) são médias de novembro de 2026 a outubro de 2027, os meses de produção que geram a receita de 2027. O fator de produção (q) vale 1 na previsão.

```
Necessidade de aporte        N(c) = N0 + E · c / cE
Receita do Rioprevidência    R(B, c, q) = K0 + q · (K1 + β · B · c / c0)
Resultado                    S = R − N
Brent de equilíbrio          B*(c, q) = c0 · (N0 − K0 − q · K1) / (q · β · c) + (c0 / cE) · E / (q · β)
Câmbio de equilíbrio         c*(B, q) = (N0 − K0 − q · K1) / (q · β · B / c0 − E / cE)
Produção de equilíbrio       q*(B, c) = (N(c) − K0) / (K1 + β · B · c / c0)
```

A receita é afim no preço do barril em reais e proporcional à produção. Os coeficientes vêm do recálculo do modelo de previsão de R&PE do Estado: em 19 níveis de Brent, de US$ 40 a US$ 130, o resíduo da forma afim foi nulo.

| Parâmetro | Valor |
| --- | --- |
| N0, benefícios menos contribuições | R$ 22.770,7 milhões |
| E, encargos de antecipação de royalties no câmbio-base | R$ 757,5 milhões |
| K0 | −R$ 2.842,9 milhões |
| K1 | R$ 2.950,9 milhões |
| β, por US$ de Brent no câmbio-base | R$ 332,0 milhões |
| B0, Brent-base | US$ 88,39 |
| c0 e cE, câmbio-base | R$ 5,5365 |

Com esses valores, o Brent de equilíbrio de 2027 é 377,93 dividido pelo câmbio, mais 2,28, em US$ por barril. A parcela de US$ 2,28 vem dos encargos de antecipação, que são indexados ao dólar.

## Cenário-base de 2027

| Medida | Valor |
| --- | --- |
| Receita bruta de R&PE do Estado | R$ 35,26 bilhões |
| R&PE destinada ao Rioprevidência | R$ 29,45 bilhões |
| Necessidade de aporte | R$ 23,53 bilhões |
| Excedente financeiro | R$ 5,92 bilhões |
| Brent de equilíbrio | US$ 70,54 |
| Câmbio de equilíbrio | R$ 4,39 |
| Produção de equilíbrio | 18,3% abaixo da prevista |

Cada US$ 1 no Brent altera o resultado em R$ 332 milhões; cada R$ 0,10 no câmbio, em R$ 516 milhões; cada 1% na produção, em R$ 323 milhões.

## Limites

- Alíquotas efetivas e deduções de participação especial ficam fixas. Para preços ou volumes muito distantes do cenário-base, a receita real se comportaria de forma menos regular.
- A variação de produção é aplicada por igual a petróleo e gás, em todos os campos e meses. O efeito sobre a participação especial tende a ser maior do que o mostrado.
- O cálculo cobre um exercício e não mostra o fluxo mensal de caixa.
- A fronteira indica onde está o equilíbrio, não a probabilidade de cruzá-lo.

## Fontes

Previsão de R&PE do Estado do Rio de Janeiro para 2027 e resumo de receitas e despesas previdenciárias de 14 de dezembro de 2026.

## Autoria

Rodrigo Martins e Sarah Toledo, pesquisadores criadores da calculadora.

## Como citar

MARTINS, Rodrigo; TOLEDO, Sarah. **Fronteira de Equilíbrio Previdenciário**: calculadora do Brent de equilíbrio do Rioprevidência. Versão 1.0.0. Rio de Janeiro, 2026.

Os dados de citação em formato legível por máquina estão em `CITATION.cff`.

## Licença

O código e o texto desta página estão sob a licença MIT (arquivo `LICENSE`): podem ser usados, alterados e redistribuídos, desde que se mantenha o aviso com o nome dos autores. A licença não abrange os dados de previsão do Estado do Rio de Janeiro usados na calibração.
