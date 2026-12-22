# Fronteira de Equilíbrio Previdenciário

Calculadora do Brent de equilíbrio do Rioprevidência em 2027.

A página mostra, para o Brent médio, o câmbio médio e a produção escolhidos, se a receita de royalties e participação especial (R&PE) destinada ao Rioprevidência cobre a necessidade de aporte da previdência do Estado do Rio de Janeiro. O conjunto de combinações de Brent e câmbio em que as duas se igualam é a Fronteira de Equilíbrio Previdenciário.

## Como usar

Acessar https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/ ou abrir `index.html` no navegador. Não há instalação nem servidor.

- **Calculadora.** Escolher o Brent, o câmbio e a variação da produção. A página devolve o excedente ou a insuficiência financeira, o Brent, o câmbio e a produção de equilíbrio, e a conta do cenário, com as destinações obrigatórias da receita bruta (PASEP, municípios, FECAM, FISED, FSERJ e FUNPDEC). Clicar ou arrastar no mapa também escolhe o cenário. Os botões de cenários de referência (Recorrente 80%, PLOA, Revisão e Otimista) preenchem os três valores de uma vez.
- **Calculadora mensal.** Brent, câmbio e produção por mês de produção e receita, securitização de royalties, benefícios e contribuições por mês de caixa, cada um com valor previsto e valor realizado. O previsto segue o cenário escolhido na guia Calculadora e pode ser alterado mês a mês; o realizado, quando preenchido, substitui o previsto. A guia mostra o resultado de cada mês, o acumulado no ano, o Brent de equilíbrio nos meses ainda sem valor realizado e, no fim, a conta do ano, da receita bruta ao resultado, com as destinações obrigatórias.
- **Receita recorrente.** Receitas estrutural e recorrente de R&PE em 2027, comparadas com a Revisão: camadas da receita prevista (receita recorrente, margem de prudência e excedente conjuntural), relação com os cenários PLOA e Recorrente 80%, cobertura da necessidade de aporte em cada cenário, três gráficos didáticos (o preço do barril em cada ano contra o nível recorrente, a distribuição de longo prazo do preço e a volta à média), conta do ano por cenário e notas de método. O método completo está na seção 9 da guia Metodologia e na nota metodológica em PDF.
- **Tabela de cenários.** Resultado, receita do Rioprevidência ou receita bruta do Estado por Brent e câmbio, em R$ milhões.
- **Premissas.** Alterar os componentes da necessidade de aporte e a securitização de royalties. As alterações ficam guardadas apenas no navegador.
- **Metodologia.** Texto em formato de artigo com o método da calculadora, cujos números e tabelas acompanham o cenário, a produção e as premissas escolhidos, com PDF (A4) em duas versões. A nota metodológica traz o quadro-resumo do cenário, a figura da fronteira, a projeção em relação à LOA e o texto completo, incluindo as receitas estrutural e recorrente, com um anexo de robustez e estabilidade do nível recorrente. O relatório gerencial cabe em uma página: síntese, números-chave, figura da fronteira, cenários de referência, conta do ano diante da LOA e sensibilidades. O PDF é gerado no navegador pela biblioteca pdfmake (licença MIT), carregada da internet no primeiro uso. O texto cobre: necessidade de aporte, resposta da receita, destinações obrigatórias, pontos de equilíbrio, sensibilidades, cenários, calculadora mensal e piso prudencial.
- **Atualização.** Guia restrita, aberta com senha pelo cadeado «Área restrita» no rodapé. Carregar a planilha de previsão de R&PE (.xlsx) para atualizar o cenário Revisão e todo o modelo, ou a planilha oficial da LOA para atualizar apenas o cenário PLOA. A guia mostra a conferência entre a página e a planilha e gera a página atualizada para publicação.

## Método

Brent (B) e câmbio (c) são médias de novembro de 2026 a outubro de 2027, os meses de produção que geram a receita de 2027. Os royalties entram no caixa dois meses após a produção; a participação especial é trimestral, paga em fevereiro, maio, agosto e novembro, e a de fevereiro refere-se a outubro, novembro e dezembro do ano anterior. O fator de produção (q) vale 1 na previsão.

```
Necessidade de aporte        N = benefícios − contribuições + PASEP
Receita líquida              L(B, c, q) = K0 + q · (K1 + β · B · c / c0)
Base do FSERJ                G(B, c, q) = receita bruta − transferência aos municípios / 0,99, também afim no barril em reais
FSERJ                        F = 30% · max(0, G − base de 2026)
Securitização de royalties   E · c / cE
Receita do Rioprevidência    R = L − F − E · c / cE
Resultado                    S = R − N
Brent de equilíbrio          B*(c, q) = c0 · (N − K0 − q · K1) / (q · β · c) + (c0 / cE) · E / (q · β)
Câmbio de equilíbrio         c*(B, q) = (N − K0 − q · K1) / (q · β · B / c0 − E / cE)
Produção de equilíbrio       q*(B, c) = (N + E · c / cE − K0) / (K1 + β · B · c / c0)
```

A securitização de royalties é dívida da SEFAZ, e não despesa do Rioprevidência: sai da receita antes da parcela do Rioprevidência e não entra na necessidade de aporte. A receita é afim no preço do barril em reais e proporcional à produção. Os coeficientes vêm do recálculo do modelo de previsão de R&PE do Estado, com os royalties a dois meses da produção: em cenários com Brent de US$ 50 a US$ 125, câmbio de R$ 4,40 a R$ 6,80 e produção até 30% abaixo ou acima da prevista, a fórmula reproduziu o modelo sem resíduo. A previsão usada na calibração, que é o cenário Revisão, tem Brent médio de US$ 88,39 e câmbio médio de R$ 5,54. Os câmbios aparecem com duas casas decimais; o da Revisão é a média mensal da previsão e entra no cálculo sem arredondamento.

| Parâmetro | Valor |
| --- | --- |
| N, benefícios menos contribuições | R$ 22.770,7 milhões |
| E, securitização de royalties ao câmbio de R$ 5,20 | R$ 757,5 milhões |
| K0 | −R$ 4.526,7 milhões |
| K1 | R$ 3.087,1 milhões |
| β, por US$ de Brent ao câmbio de R$ 5,54 | R$ 345,0 milhões |
| c0, câmbio da calibração | R$ 5,54 |
| Base de 2026 do FSERJ, receita bruta menos a parte dos municípios | R$ 29.498,0 milhões |
| cE, câmbio de referência da securitização | R$ 5,20 |

Com esses valores, o Brent de equilíbrio de 2027 é 388,53 dividido pelo câmbio, mais 2,34, em US$ por barril. A parcela de US$ 2,34 vem da securitização de royalties, indexada ao dólar. As três fórmulas de equilíbrio acima valem sem aporte ao FSERJ, que é o caso na fronteira com as premissas padrão: ali a receita bruta menos a parte dos municípios fica abaixo da base de 2026. Quando há aporte, a calculadora resolve o equilíbrio com a receita já reduzida. A securitização é o valor da legislação orçamentária, tomado ao câmbio de R$ 5,20 do cenário PLOA (hipótese).

## Cenário Revisão

Cenário em que a página abre: as premissas da última revisão da previsão de receita de R&PE, com Brent de US$ 88,39, câmbio de R$ 5,54 e a produção da previsão.

| Medida | Valor |
| --- | --- |
| Receita bruta de R&PE do Estado | R$ 34,76 bilhões |
| FSERJ | R$ 0,84 bilhão |
| Securitização de royalties | R$ 0,81 bilhão |
| R&PE destinada ao Rioprevidência | R$ 27,41 bilhões |
| Necessidade de aporte | R$ 22,77 bilhões |
| Excedente financeiro | R$ 4,64 bilhões |
| Brent de equilíbrio | US$ 72,51 |
| Câmbio de equilíbrio | R$ 4,52 |
| Produção de equilíbrio | 16,3% abaixo da prevista |

Nesse cenário há aporte ao FSERJ, que fica com 30% do ganho da receita bruta menos a parte dos municípios: cada US$ 1 no Brent altera o resultado em R$ 230 milhões; cada R$ 0,10 no câmbio, em R$ 352 milhões; cada 1% na produção, em R$ 224 milhões. A folga equivale a uma queda de 18,0% no Brent.

As destinações obrigatórias somam R$ 6,54 bilhões: PASEP, R$ 0,35 bilhão; municípios, R$ 2,45 bilhões; FECAM, R$ 1,59 bilhão; FISED, R$ 1,29 bilhão; FSERJ, R$ 0,84 bilhão; FUNPDEC, R$ 0,03 bilhão. Pela regra aprovada em dezembro de 2026, o FSERJ recebe 30% do ganho, em relação a 2026, da receita bruta menos a parte dos municípios. Essa parte é 25% dos royalties até 5%: 24,75% vão na transferência aos municípios e 0,25% no PASEP dos municípios, incluído no PASEP de 1% da receita bruta; por isso é a transferência dividida por 0,99. A base de 2026, de R$ 29,50 bilhões (receita bruta de R$ 31,77 bilhões menos R$ 2,28 bilhões dos municípios: R$ 2,25 bilhões de transferência e R$ 0,02 bilhão de PASEP), é a da 10ª revisão da receita daquele ano. Sem ganho, não há aporte. O FUNPDEC tem linha própria, e o valor do FECAM já está sem ele.

## Cenário PLOA

Brent de US$ 81,58 e câmbio de R$ 5,20, com a produção da previsão. Neste cenário, a receita bruta e a do Rioprevidência antes da securitização são os valores oficiais extraídos da legislação orçamentária de 2027, no ano e por mês de caixa, e os pontos de equilíbrio partem deles, com as respostas do modelo. Nos demais cenários, a receita é calculada pelo modelo.

| Medida | Valor |
| --- | --- |
| Receita bruta de R&PE do Estado | R$ 29,55 bilhões |
| R&PE do Rioprevidência antes da securitização | R$ 24,60 bilhões |
| Securitização de royalties | R$ 0,76 bilhão |
| R&PE destinada ao Rioprevidência | R$ 23,84 bilhões |
| Necessidade de aporte | R$ 22,77 bilhões |
| Excedente financeiro | R$ 1,07 bilhão |
| Brent de equilíbrio | US$ 78,29 |
| Câmbio de equilíbrio | R$ 4,98 |
| Produção de equilíbrio | 3,6% abaixo da prevista |

As destinações obrigatórias oficiais somam R$ 4,96 bilhões: PASEP, R$ 0,30 bilhão; municípios, R$ 2,21 bilhões; FECAM, R$ 1,35 bilhão; FISED, R$ 1,08 bilhão; FSERJ, sem recursos; FUNPDEC, R$ 0,02 bilhão.

Em torno desse cenário, pelo modelo, cada US$ 1 no Brent altera o resultado em R$ 324 milhões; cada R$ 0,10 no câmbio, em R$ 494 milhões; cada 1% na produção, em R$ 295 milhões.

## Receita estrutural e receita recorrente

A receita recorrente é a receita de R&PE obtida com o barril em reais no nível recorrente, o preço que a média do ano supera em 80% dos anos; a receita estrutural usa o preço médio de longo prazo. Os dois níveis vêm de um modelo de reversão à média do preço mensal do barril em reais (Brent da EIA vezes o câmbio médio do BCB, a preços de novembro de 2026 pelo IPCA, de janeiro de 2003 a novembro de 2026), com metade de cada desvio desfeita em cerca de 9 meses. O preço de cada ano é a média dos 12 meses de produção, de novembro a outubro.

```
Modelo do preço              ln P_t = c + φ · ln P_(t−1) + ε_t
Receita estrutural           barril no preço médio de longo prazo da média de 12 meses
Receita recorrente           barril no percentil 20 da média de 12 meses
```

Os níveis vigentes são a média das quatro últimas estimativas trimestrais (fevereiro, maio, agosto e novembro): R$ 411,7 por barril para a receita estrutural e R$ 334,5 para a recorrente, a preços de novembro de 2026. O fator 1,0266, do IPCA esperado no Focus, leva os dois aos preços dos meses de produção de 2027. Nos dois níveis, o mesmo barril entra em todos os meses de produção, ao câmbio médio da Revisão e com a produção prevista.

| Medida | Revisão | Estrutural | Recorrente |
| --- | --- | --- | --- |
| Barril em reais | R$ 489,37 | R$ 422,71 | R$ 343,39 |
| Brent ao câmbio de R$ 5,54 | US$ 88,39 | US$ 76,35 | US$ 62,02 |
| Receita bruta de R&PE do Estado | R$ 34,76 bilhões | R$ 29,64 bilhões | R$ 23,82 bilhões |
| R&PE destinada ao Rioprevidência | R$ 27,41 bilhões | R$ 23,92 bilhões | R$ 19,01 bilhões |
| Resultado | R$ 4,64 bilhões | R$ 1,15 bilhão | −R$ 3,76 bilhões |
| Cobertura | 120,4% | 105,1% | 83,5% |

A receita recorrente responde por 68,5% da receita bruta prevista; a margem de prudência, entre a receita recorrente e a estrutural, soma R$ 5,83 bilhões, e o excedente conjuntural, do preço previsto acima do nível de longo prazo, R$ 5,11 bilhões. Fora da amostra, com os níveis vigentes em agosto do ano anterior, o preço médio do ano superou o nível recorrente em 8 de 12 anos, de 2015 a 2026; as falhas foram 2015 a 2017, na queda longa do petróleo, e 2020. A receita recorrente cobre só o risco de preço: desvios da produção em relação à prevista, deduções da participação especial, diferença entre o preço de referência da ANP e o Brent e risco legal ficam fora.

## Cenários de referência

| Cenário | Brent | Câmbio | Barril em reais | Resultado | Cobertura |
| --- | --- | --- | --- | --- | --- |
| Recorrente 80% | US$ 62,02 | R$ 5,54 | R$ 343,39 | −R$ 3,76 bilhões | 83,5% |
| PLOA | US$ 81,58 | R$ 5,20 | R$ 424,22 | R$ 1,07 bilhão | 104,7% |
| Revisão | US$ 88,39 | R$ 5,54 | R$ 489,37 | R$ 4,64 bilhões | 120,4% |
| Otimista | US$ 100,00 | R$ 5,85 | R$ 585,00 | R$ 8,57 bilhões | 137,6% |

O PLOA traz as premissas do projeto de lei orçamentária, com o barril em reais 13% abaixo do cenário Revisão. O Recorrente 80% põe o barril no nível recorrente em todos os meses de produção, cerca de 30% abaixo, e o otimista fica cerca de 20% acima. Em todos, a produção segue a previsão do modelo. No Recorrente 80%, a receita sai da previsão com o barril igual em todos os meses, sem a forma da trajetória da Revisão, e não cobre a necessidade de aporte.

## Calculadora mensal

A receita do Rioprevidência em cada mês de caixa k, antes da securitização, soma uma parte fixa e a resposta a cada mês de produção i:

```
Receita do mês de caixa      R_k = A_k + Σ_i q_i · (H_ik + G_ik · B_i · c_i)
Necessidade do mês           N_k = benefícios_k − contribuições_k
Resultado do ano             S = Σ_k (R_k − securitização_k − N_k)
```

Os coeficientes A, H e G vêm do mesmo recálculo do modelo de previsão, com um mês de produção alterado de cada vez; em trajetórias com Brent, câmbio e produção diferentes em cada mês, a soma reproduziu o modelo mês a mês sem resíduo. A produção de novembro de 2026 entra no caixa de janeiro (royalties) e de fevereiro (participação especial); a de outubro de 2027, no de dezembro, e sua participação especial fica para fevereiro de 2028.

O previsto de cada mês segue o cenário escolhido na guia Calculadora, que abre na Revisão; a guia mensal não tem seleção de cenário própria. No perfil da Revisão, cada mês mantém a proporção da trajetória dessa previsão e o resultado do ano coincide com o da calculadora. No valor constante, todos os meses recebem o Brent e o câmbio médios do cenário: na Revisão, o excedente passa de R$ 4,64 bilhões para R$ 4,51 bilhões. O FSERJ do ano é descontado da receita prevista de dezembro; a receita realizada, onde houver, desloca a base do FSERJ na mesma proporção em que desloca a receita do Rioprevidência. No cenário PLOA, o previsto usa a trajetória mensal de Brent e câmbio e a receita mensal oficiais; valores alterados ou realizados deslocam essa receita pelas respostas do modelo. No Recorrente 80%, todos os meses recebem o Brent e o câmbio do nível recorrente, e o resultado do ano coincide com o da calculadora.

Os benefícios entram em 13 parcelas, com a 13ª em dezembro, e a securitização em 12 parcelas iguais; as duas distribuições são hipóteses. As contribuições seguem a estimativa mensal de receita para 2027. Todos os valores mensais podem ser alterados, e os valores digitados ficam guardados apenas no navegador.

A conta do ano, no fim da guia, soma os meses: a receita bruta e cada destinação obrigatória respondem a cada mês de produção pela mesma forma da receita do Rioprevidência, com coeficientes medidos no mesmo recálculo, que reproduziram o modelo sem resíduo. Quando há receita realizada, uma linha mostra a diferença entre o realizado e o previsto nos meses preenchidos.

A última seção compara o projetado na guia, com o previsto e o realizado, com os valores oficiais da LOA 2027: Brent, câmbio e produção médios, receita bruta, destinações obrigatórias, securitização de royalties, receita do Rioprevidência, necessidade de aporte e resultado no ano. Na LOA, a securitização e a necessidade de aporte saem das premissas padrão, a securitização ao câmbio de R$ 5,20, e a receita do Rioprevidência é o valor oficial menos a securitização.

## Atualização do modelo

A guia Atualização refaz a calibração no navegador, a partir da planilha de previsão de R&PE do Estado. O arquivo não é enviado a servidor algum.

A guia fica escondida e abre com senha, pelo cadeado «Área restrita» no rodapé, até fechar a aba do navegador. A página guarda só um resumo da senha (PBKDF2-SHA-256 com sal, 600 mil iterações), gravado junto com o modelo, e a conferência é feita no navegador. A senha esconde a guia, mas não impede quem examinar o código da página; como as atualizações valem só no navegador em que foram feitas e o endereço público só muda com o envio de um `index.html` novo, isso basta para manter a guia fora do uso público.

- **Criar a senha.** Sem resumo gravado, a senha só pode ser criada no arquivo da página salvo no computador ou na visualização da página dentro de outra página; no endereço público, a guia aparece como indisponível. Depois de criar a senha, gerar a página e enviá-la ao GitHub.
- **Trocar a senha.** Na própria guia, com o botão **Trocar senha**. A nova senha vale no navegador em que foi criada até a página gerada ser enviada ao GitHub.
- **Bloquear.** Esconde de novo a guia, sem esperar o fechamento da aba.

Com a guia aberta:

- **Atualizar Revisão.** A página lê a planilha, recalcula as fórmulas e compara o resultado com os valores gravados pelo Excel; se algum valor não for reproduzido, a planilha é recusada, com a indicação da célula. Em seguida, mede a resposta da receita e das destinações a Brent, câmbio e produção, mês a mês (US$ 10 a mais no Brent e 20% a mais na produção prevista de cada mês de produção), e confere a forma do modelo em trajetórias com valores diferentes em cada mês. Entradas e resultados são localizados pela guia `Calculadora` da planilha; sem ela, pelos rótulos das abas `Cambio&Brent`, `Receita de Part. Gov.`, `Prod. Petróleo` e `Prod. Gás`.
- **Guia Calculadora.** Aba da própria planilha, só com ligações (`=Aba!Célula`): por mês de produção, Brent, câmbio e o cabeçalho e o total do mês nas abas de produção de petróleo e de gás; por mês de caixa, receita bruta, PASEP, Municípios, FECAM, FISED, FUNPDEC e a receita do Rioprevidência antes do FSERJ (receita bruta menos as destinações). A página acha as linhas pelos rótulos da coluna A da guia e segue cada ligação até a célula de origem. Linhas e colunas inseridas, rótulos trocados ou abas renomeadas no restante da planilha não afetam a leitura, porque o Excel ajusta as ligações. A conferência da página informa se os dados vieram da guia ou dos rótulos das abas.
- **Meses realizados.** Mês que a planilha já traz com valor realizado deixa de responder a preço e produção e entra na parcela fixa. Brent e câmbio médios da guia Calculadora passam a ser os dos meses de produção em aberto, e a guia Calculadora mensal recebe os valores realizados.
- **Atualizar LOA.** Lê, de uma planilha de mesma estrutura, os valores oficiais do cenário PLOA: Brent e câmbio por mês, receita bruta, destinações e receita do Rioprevidência por mês de caixa. Nada é recalculado.
- **Planilha de outro ano.** É lida e conferida, mas não altera o modelo; pode ser aplicada apenas para teste, até a página ser recarregada.
- **FSERJ e despesa.** A regra do FSERJ e a base de 2026 são as da calculadora; o Fundo Soberano calculado na planilha aparece na conferência. As premissas da necessidade de aporte e da securitização continuam na guia Premissas.

As atualizações ficam guardadas no navegador em que foram feitas. Para publicá-las:

1. Na guia Atualização, usar o botão **Gerar página para o GitHub**, que salva um arquivo `index.html` com o modelo atualizado e o resumo da senha gravados nele.
2. No repositório, substituir o `index.html` pelo arquivo salvo (Add file › Upload files › Commit changes).
3. Aguardar a publicação do GitHub Pages, de um a dois minutos, e recarregar a página.

O botão **Restaurar o modelo da página** desfaz as atualizações guardadas no navegador. O nome da planilha e a data da leitura ficam gravados na página gerada e aparecem na guia Atualização. Os valores das tabelas deste arquivo são os da previsão de 14 de dezembro de 2026, lida da planilha em 17 de dezembro de 2026, com os níveis de referência do barril estimados com dados até novembro de 2026; depois de uma nova atualização, valem os mostrados na página.

## Limites

- Alíquotas efetivas e deduções de participação especial ficam fixas. Para preços ou volumes muito distantes da previsão usada na calibração, a receita real se comportaria de forma menos regular.
- A variação de produção é aplicada por igual a petróleo e gás, em todos os campos e meses. O efeito sobre a participação especial tende a ser maior do que o mostrado.
- A guia Calculadora mantém o perfil mensal de preços da previsão usada na calibração, exceto nos cenários PLOA, com a trajetória oficial, e Recorrente 80%, com o mesmo barril em todos os meses. Um cenário com outra distribuição ao longo dos meses dá receita diferente para a mesma média; a guia Calculadora mensal permite alterar cada mês.
- A distribuição mensal de benefícios e da securitização é hipótese, não cronograma de caixa.
- Na receita realizada, o preço de referência da ANP não acompanha exatamente o Brent; por isso a guia mensal aceita o valor creditado em cada mês.
- A receita recorrente cobre só o risco de preço; fora da amostra, o preço médio do ano superou o nível recorrente em 8 de 12 anos; o modelo subestima quedas longas, como a de 2015 a 2017.
- A fronteira indica onde está o equilíbrio, não a probabilidade de cruzá-lo.

## Fontes

Previsão de R&PE do Estado do Rio de Janeiro para 2027 e receitas e despesas previdenciárias de 14 de dezembro de 2026 (totais do ano e estimativa mensal das contribuições). Previsão de R&PE de 2026, 10ª revisão, para a base do FSERJ. Valores oficiais do cenário PLOA extraídos da legislação orçamentária de 2027. Para a receita recorrente: Brent diário da EIA (série EIA366_PBRENT366 do Ipeadata), câmbio médio mensal e IPCA do Banco Central (séries 3698 e 433 do SGS) e expectativas de IPCA do Focus de 11 de dezembro de 2026.

## Autoria

Rodrigo Martins e Sarah Toledo, pesquisadores criadores da calculadora.

## Como citar

MARTINS, Rodrigo; TOLEDO, Sarah. **Fronteira de Equilíbrio Previdenciário**: calculadora do Brent de equilíbrio do Rioprevidência. Versão 1.0.0. Rio de Janeiro, 2026. Disponível em: https://rodsantosmartins.github.io/Fronteira-de-Equilibro-Rioprevidencia/.

Os dados de citação em formato legível por máquina estão em `CITATION.cff`.

## Licença

Conteúdo licenciado sob a [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Pode ser copiado, adaptado e redistribuído, inclusive para fins comerciais, desde que seja citada a autoria (Rodrigo Martins e Sarah Toledo) e indicado se houve alterações. Veja o arquivo `LICENSE`. A licença não abrange os dados de previsão do Estado do Rio de Janeiro usados na calibração.
